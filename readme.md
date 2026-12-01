# Switch Backup (`switch_backup.py`)

Concurrent Telnet-based configuration backup tool for Cisco 2960 (`c2960`), Cisco SF350 (`sf350`), and HP ProCurve (`hp`) network switches using `telnetlib3` (`asyncio`).

> **Security note:** Telnet transmits usernames, passwords, and configurations in cleartext. Run this tool only on a trusted management network, and keep `.env` readable only by the owner (`chmod 600 .env` on Linux).

## Features

- **Concurrent backups** using `asyncio` (configurable worker limit, default `10`).
- **Two backup methods**:
  - `local` (default): runs `show running-config` over Telnet and saves the config locally.
  - `tftp`: instructs the switch to copy `running-config` to a TFTP server, optionally waits for the file on a local/mounted share (`--tftp-root`), moves it into a dated `<MMDDYYYY>` subfolder, and verifies file size.
- **Credential fallback & caching**: tries configured credential IDs in order, remembers the last working credential ID per switch in `credential_cache.json` (IDs only, no passwords), and skips retries when all credentials are rejected to avoid account lockouts.
- **Troubleshooting artifacts**: writes `backup.log`, `summary.csv`, and `failed_transcripts/<switch>.txt` (or `transcripts/` for all switches with `--transcripts`).
- **Linux/systemd ready**: enforces `umask 0077` on POSIX, uses `flock` (`<output>/.switch_backup.lock`) to prevent overlapping runs, and includes a `systemd` service/timer installer.

## Requirements

- Python 3.9+
- Dependencies listed in `requirements.txt`:
  - `telnetlib3>=5.0`
  - `python-dotenv>=1.0`
  - `rich>=13`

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

### 2. Inventory (`inventory.csv`)

Define switches in `inventory.csv` with the header `name,host,model,credentials,port`:

```csv
name,host,model,credentials,port
MDF1,172.16.1.201,c2960,2,
IDF 13.3,172.16.1.21,hp,3,
PG Main Sw1,172.16.1.47,sf350,1 2,
```

- `name`: unique switch identifier (lines starting with `#` or blank names are skipped).
- `host`: IP address or hostname.
- `model`: `c2960`, `sf350`, or `hp`.
- `credentials`: credential ID(s) to try in order (e.g. `3` or `1 2`); leave blank to try all defined credentials.
- `port`: optional Telnet port (defaults to `23`).

## Usage

### Linux / macOS

```bash
# Back up all switches using the local method
./venv/bin/python switch_backup.py

# Preview the switches and credentials that would be used
./venv/bin/python switch_backup.py --list

# Back up specific switches (by name or IP)
./venv/bin/python switch_backup.py --only MDF1 172.16.1.21

# Back up via TFTP and verify files on a mounted share
./venv/bin/python switch_backup.py -m tftp --tftp-server 192.168.36.85 --tftp-root /mnt/tftp --require-mount
```

### Windows (CMD)

```cmd
:: Back up all switches using the local method
venv\Scripts\python switch_backup.py

:: Preview the switches and credentials that would be used
venv\Scripts\python switch_backup.py --list

:: Back up specific switches (by name or IP)
venv\Scripts\python switch_backup.py --only MDF1 172.16.1.21

:: Back up via TFTP to a local folder
venv\Scripts\python switch_backup.py -m tftp --tftp-server 192.168.36.85 --tftp-root C:\backup\cisco

:: Back up via TFTP to a Windows network share (UNC path)
venv\Scripts\python switch_backup.py -m tftp --tftp-server 192.168.36.85 --tftp-root \\server\tftp
```

### CLI Options

| Flag | Default | Description |
| --- | --- | --- |
| `-i`, `--inventory` | `inventory.csv` | Path to inventory CSV |
| `-o`, `--output` | `backups` | Base output directory |
| `-n`, `--only` | — | Only back up specified switch names or IPs |
| `--list` | `false` | Show target switches and `.env` credentials, then exit |
| `-m`, `--method` | `local` | Backup method: `local` or `tftp` |
| `--tftp-server` | `TFTP_SERVER` or `192.168.36.85` | TFTP server IP passed to the switch |
| `--tftp-root` | — | Local or mounted path to the TFTP root folder for filing into `<MMDDYYYY>` and verifying |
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

```text
backups/
├── .switch_backup.lock          # POSIX single-instance lock
├── credential_cache.json        # Last working credential ID per switch
└── 10202026/                    # Run date (MMDDYYYY)
    ├── MDF1-172.16.1.201-201026.config
    ├── backup.log
    ├── summary.csv
    └── failed_transcripts/      # Created if any switch fails (or transcripts/ with --transcripts)
```

The script exits with status `0` if all switches succeed, or `1` if any switch fails.

## Mounting a Remote TFTP Share (Linux / LXC)

If the TFTP server is on another machine and you use `--method tftp --tftp-root /mnt/tftp --require-mount`:

1. If running inside an LXC container, ensure the container is **privileged**.
2. Install `cifs-utils`.
3. Add a mount entry to `/etc/fstab`:

```fstab
//<IP>/network_device/tftp  /mnt/tftp  cifs  username=xxx,password=xxx,uid=switchbackup,gid=switchbackup,dir_mode=0770,file_mode=0660,vers=3.0,_netdev,nofail  0 0
```

## Systemd Deployment (Linux)

The `deploy/` directory provides an installer and unit files to run backups nightly at `02:00`:

```bash
sudo bash deploy/install.sh
```

This installs the script to `/opt/switch-backup`, creates the `switchbackup` system user, configures `/var/backups/switches` as the output directory, and installs `switch-backup.service` and `switch-backup.timer`. After editing `/opt/switch-backup/.env` and `/opt/switch-backup/inventory.csv`:

```bash
# Test one switch
sudo -u switchbackup /opt/switch-backup/venv/bin/python /opt/switch-backup/switch_backup.py -o /var/backups/switches --only MDF1

# Enable nightly timer
sudo systemctl enable --now switch-backup.timer

# Run immediately / check logs
sudo systemctl start switch-backup
systemctl status switch-backup
journalctl -u switch-backup
```

## Cron Scheduler (Linux)

If you prefer `cron` over the `systemd` timer (for example, in minimal containers), install [deploy/switch-backup.cron](deploy/switch-backup.cron) to `/etc/cron.d/switch-backup` (runs nightly at `02:00` as `switchbackup`):

```bash
sudo install -m 644 deploy/switch-backup.cron /etc/cron.d/switch-backup
```

Edit `/etc/cron.d/switch-backup` if you want to switch from the `local` method to `tftp` (`-m tftp --tftp-server 192.168.36.85 --tftp-root /mnt/tftp --require-mount`).

Or add a user crontab entry directly (`crontab -e`):

```cron
# Local method (nightly at 02:00)
0 2 * * * cd /opt/switch-backup && /opt/switch-backup/venv/bin/python /opt/switch-backup/switch_backup.py -o /var/backups/switches >> /var/backups/switches/cron.log 2>&1

# TFTP method with mounted share (nightly at 02:00)
# 0 2 * * * cd /opt/switch-backup && /opt/switch-backup/venv/bin/python /opt/switch-backup/switch_backup.py -o /var/backups/switches -m tftp --tftp-server 192.168.36.85 --tftp-root /mnt/tftp --require-mount >> /var/backups/switches/cron.log 2>&1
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
