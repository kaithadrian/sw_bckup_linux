# Switch Backup (`switch_backup.py`)

Concurrent configuration backup tool for Cisco 2960 (`c2960`), Cisco SF350 (`sf350`), and HP ProCurve (`hp`) switches over Telnet (`telnetlib3`), and MikroTik RouterOS v6/v7 (`mikrotik`) devices over SSH/SFTP (`asyncssh`).

> **Security note:** Telnet transmits usernames, passwords, and configurations in cleartext. Run this tool only on a trusted management network, and keep `.env` readable only by the owner (`chmod 600 .env` on Linux).

## Features

- **Concurrent backups** using `asyncio` (configurable worker limit, default `10`).
- **Two backup methods**:
  - `local` (default): runs `show running-config` over Telnet and saves the config locally.
  - `tftp`: instructs the switch to copy `running-config` to a TFTP server, optionally waits for the file on a local/mounted share (`--tftp-root`), moves it into a dated `<MMDDYYYY>` subfolder, and verifies file size.
- **Credential fallback & caching**: tries configured credential IDs in order, remembers the last working credential ID per switch in `credential_cache.json` (IDs only, no passwords), and skips retries when all credentials are rejected to avoid account lockouts.
- **Troubleshooting artifacts**: writes `backup.log`, `summary.csv`, and `failed_transcripts/<switch>.txt` (or `transcripts/` for all switches with `--transcripts`).
- **Cron & automation ready**: enforces `umask 0077` on POSIX, uses `flock` (`<output>/.switch_backup.lock`) to prevent overlapping runs, and includes a `cron` schedule file (`deploy/switch-backup.cron`).

## Requirements

- Python 3.9+
- Dependencies listed in `requirements.txt`:
  - `telnetlib3>=5.0`
  - `python-dotenv>=1.0`
  - `rich>=13`
  - `asyncssh>=2.14`

## Installation

Create a virtual environment and install dependencies:

```bash
python3 -m venv venv
./venv/bin/pip install -r requirements.txt
```

On Windows (CMD / PowerShell):

```cmd
python -m venv venv
venv\Scripts\pip install -r requirements.txt
```

## Configuration

### 1. Credentials (`.env`)

Create a `.env` file in the project directory (or current working directory) with numbered or named credential IDs:

```env
CRED_1_USER=admin
CRED_1_PASSWORD=secret1

CRED_2_USER=netadmin
CRED_2_PASSWORD=secret2

# Optional: override the default TFTP server IP (192.168.36.85)
# TFTP_SERVER=192.168.36.85
```

If `CRED_<id>_PASSWORD` is omitted, the script prompts interactively when run from a terminal (non-interactive runs such as `cron` or `systemd` require passwords to be set in `.env`).

On Linux, restrict permissions on `.env`:

```bash
chmod 600 .env
```

### 2. Inventory (`inventories/*_inv.csv` or `inventory.csv`)

Define switches in per-location CSV files under `inventories/` named `<location>_inv.csv` (for example `inventories/kmg_inv.csv`, `inventories/dc_inv.csv`, `inventories/veranza_inv.csv`) or a single `inventory.csv`, using the header `name,host,model,credentials,port`:

```csv
name,host,model,credentials,port
MDF1,172.16.1.201,c2960,1,
IDF 13.3,172.16.1.21,hp,3,
PG Main Sw1,172.16.1.47,sf350,2,
```

- `name`: unique switch identifier within the file (lines starting with `#` or blank names are skipped).
- `host`: IP address or hostname.
- `model`: `c2960`, `sf350`, `hp`, or `mikrotik` (supports RouterOS v6 & v7 over SSH/SFTP, saving both `.rsc` and `.backup` and cleaning the `.backup` off flash).
- `credentials`: credential ID(s) to try in order (e.g. `3` or `1 2`); leave blank to try all defined credentials.
- `port`: optional port (defaults to `23` for Telnet models, `22` for `mikrotik`).

When `-i` is omitted, the script automatically discovers all `inventories/*_inv.csv` files (or falls back to `inventory.csv` / `*_inv.csv` in the project root) and stores each location's backups in its own `<location>/` subfolder.

## Usage

### Linux / macOS

```bash
# Back up all locations (*_inv.csv) using the local method
./venv/bin/python switch_backup.py

# Back up specific location inventory file(s)
./venv/bin/python switch_backup.py -i inventories/kmg_inv.csv
./venv/bin/python switch_backup.py -i inventories/kmg_inv.csv inventories/dc_inv.csv

# Preview the switches and credentials that would be used
./venv/bin/python switch_backup.py --list

# Back up specific switches (by name or IP, across all inventories)
./venv/bin/python switch_backup.py --only MDF1 172.16.1.21

# Back up via TFTP and verify files on a mounted share
./venv/bin/python switch_backup.py -m tftp --tftp-server 192.168.36.85 --tftp-root /mnt/switch_backup --require-mount
```

### Windows (CMD)

```cmd
:: Back up all locations (*_inv.csv) using the local method
venv\Scripts\python switch_backup.py

:: Back up specific location inventory file(s)
venv\Scripts\python switch_backup.py -i inventories\kmg_inv.csv

:: Preview the switches and credentials that would be used
venv\Scripts\python switch_backup.py --list

:: Back up specific switches (by name or IP, across all inventories)
venv\Scripts\python switch_backup.py --only MDF1 172.16.1.21

:: Back up via TFTP to a local folder
venv\Scripts\python switch_backup.py -m tftp --tftp-server 192.168.36.85 --tftp-root C:\backup\cisco

:: Back up via TFTP to a Windows network share (UNC path)
venv\Scripts\python switch_backup.py -m tftp --tftp-server 192.168.36.85 --tftp-root \\server\tftp
```

### CLI Options

| Flag | Default | Description |
| --- | --- | --- |
| `-i`, `--inventory` | `inventories/*_inv.csv` or `inventory.csv` | One or more inventory CSV files |
| `-o`, `--output` | `backups` | Base output directory |
| `-n`, `--only` | — | Only back up specified switch names or IPs |
| `--list` | `false` | Show target switches and `.env` credentials, then exit |
| `-m`, `--method` | `local` | Backup method: `local` or `tftp` |
| `--tftp-server` | `TFTP_SERVER` or `192.168.36.85` | TFTP server IP passed to the switch |
| `--tftp-root` | — | Local or mounted path to the TFTP root folder for filing into `<location>/<MMDDYYYY>` (or `<MMDDYYYY>`) and verifying |
| `--tftp-wait` | `20` | Seconds to wait for each TFTP file to appear and finish writing |
| `--require-mount` | `false` | Fail if `--tftp-root` is not a mounted filesystem |
| `-w`, `--workers` | `10` | Maximum concurrent switches |
| `--timeout` | `20` | Connection and prompt timeout (seconds) |
| `--cmd-timeout` | `120` | Command execution timeout (seconds) |
| `--switch-timeout` | `240` | Overall timeout per switch attempt (seconds) |
| `--retries` | `1` | Extra attempts after a network/CLI timeout |
| `--try-all` | `false` | Ignore `inventory.csv` credential column and try all `.env` credentials |
| `--transcripts` | `false` | Save Telnet session transcripts for all switches (failures are always saved) |

## Output Structure

With per-location inventories (`kmg_inv.csv`, `dc_inv.csv`), outputs are grouped by location (for plain `inventory.csv`, files are placed directly under `backups/<MMDDYYYY>/`):

```text
backups/
├── .switch_backup.lock              # POSIX single-instance lock
├── dc/
│   ├── credential_cache.json        # Last working credential ID per switch
│   └── 12052026/                    # Run date (MMDDYYYY)
│       ├── IDF_12.1-172.16.1.49-051226.config
│       ├── backup.log
│       ├── summary.csv
│       └── failed_transcripts/      # Created if any switch fails (or transcripts/ with --transcripts)
└── kmg/
    ├── credential_cache.json
    └── 12052026/
        └── ...
```

The script exits with status `0` if all switches succeed, or `1` if any switch fails.

## Mounting a Remote TFTP Share (Linux / LXC)

If the TFTP server is on another machine and you use `--method tftp --tftp-root /mnt/switch_backup --require-mount`:

1. If running inside an LXC container, ensure the container is **privileged**.
2. Install `cifs-utils`.
3. Add a mount entry to `/etc/fstab`:

```fstab
//<IP>/network_device/switch_backup  /mnt/switch_backup  cifs  username=xxx,password=xxx,dir_mode=0770,file_mode=0660,vers=3.0,_netdev,nofail  0 0
```

*(If running cron as a non-root user, add `uid=<user>,gid=<user>` to the options.)*

## Cron Scheduler (Linux)

Run directly from your cloned project directory (no `/opt` install needed).

From inside the project directory, install [deploy/switch-backup.cron](deploy/switch-backup.cron) to `/etc/cron.d/switch-backup` with your current user and directory filled in automatically:

```bash
sudo sed "s|/path/to/sw_bckup_linux|$PWD|g; s|<USER>|$USER|g" deploy/switch-backup.cron | sudo tee /etc/cron.d/switch-backup >/dev/null
sudo chmod 644 /etc/cron.d/switch-backup
```

Or add a user crontab entry directly (`crontab -e`), replacing `/path/to/sw_bckup_linux` with your project directory:

```cron
# Local method (nightly at 02:00)
0 2 * * * cd /path/to/sw_bckup_linux && mkdir -p backups && ./venv/bin/python switch_backup.py >> backups/cron.log 2>&1

# TFTP method with mounted share (nightly at 02:00)
# 0 2 * * * cd /path/to/sw_bckup_linux && mkdir -p backups && ./venv/bin/python switch_backup.py -m tftp --tftp-server 192.168.36.85 --tftp-root /mnt/switch_backup --require-mount >> backups/cron.log 2>&1
```

Make sure all `CRED_<id>_PASSWORD` values are set in `.env`, as `cron` runs non-interactively.

## Scheduled Runs (Windows Task Scheduler)

For non-interactive scheduled runs, ensure every `CRED_<id>_PASSWORD` is set in `.env` (otherwise the script exits because there is no terminal to prompt on).

Create a daily `02:00` task from **Command Prompt (Run as Administrator)**, replacing the path with your project folder:

```cmd
schtasks /Create /TN "SwitchBackup" /TR "cmd /c cd /d C:\path\to\sw_bckup_linux && venv\Scripts\python.exe switch_backup.py" /SC DAILY /ST 02:00 /RL HIGHEST /F
```

To test, inspect, or remove the scheduled task:

```cmd
schtasks /Run /TN "SwitchBackup"
schtasks /Query /TN "SwitchBackup" /V /FO LIST
schtasks /Delete /TN "SwitchBackup" /F
```

*(Note: on Windows, `single_instance` is a no-op because `fcntl` is POSIX-only, so keep Task Scheduler's **"Do not start a new instance"** setting enabled.)*
