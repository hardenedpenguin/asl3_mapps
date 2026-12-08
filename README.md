# M-App Install (Ruby)

Ruby-based installer for **AllStarLink 3 (ASL3)** nodes. One script (`asl3_mapp.rb`) can install **AllScan**, **DVSwitch Server**, **SM-Elite** (node dashboard), **SkywarnPlus-NG**, **saytime-weather-rb**, **sayip-node-utils**, and **internet-monitor** (mobile nodes). SM-Elite and the other hardenedpenguin packages are installed via [hardenedpenguin APT](https://github.com/hardenedpenguin/hardenedpenguin-apt); AllScan and DVSwitch use their upstream installers.

## Requirements

- Ruby 3.x (stdlib only; no gems)
- **Run with sudo only, from a user account.** The script must be invoked as `sudo ./asl3_mapp.rb ...` while logged in as a normal user. Do **not** run it as root (e.g. after `su -` or root login), and do **not** run it as a normal user without `sudo`—it will exit with an error.

## hardenedpenguin APT repository

SM-Elite, SkywarnPlus-NG, saytime-weather-rb, sayip-node-utils, and internet-monitor are installed from the [hardenedpenguin APT repository](https://github.com/hardenedpenguin/hardenedpenguin-apt). If you select any of those options, the script configures the repo once up front (keyring 1.2+ with bookworm/trixie suite support, then `apt update`) before running installs.

After installation, update those packages with:

```bash
sudo apt update
sudo apt upgrade sm-elite skywarnplus-ng saytime-weather-rb sayip-node-utils internet-monitor
```

## Download & permissions

Download the latest script to your home directory and make it executable:

```bash
cd "$HOME"
wget -O asl3_mapp.rb "https://raw.githubusercontent.com/hardenedpenguin/asl3_mapps/refs/heads/main/asl3_mapp.rb"
chmod +x asl3_mapp.rb
```

## Usage

Run the script **with sudo** from your **user account** (not as root):

```bash
sudo ./asl3_mapp.rb -a          # AllScan only
sudo ./asl3_mapp.rb -d          # DVSwitch only
sudo ./asl3_mapp.rb -s          # SM-Elite only (node dashboard; replaces Supermon-NG)
sudo ./asl3_mapp.rb -w          # SkywarnPlus-NG only
sudo ./asl3_mapp.rb -y          # saytime-weather-rb only
sudo ./asl3_mapp.rb -i          # sayip-node-utils (prompts for NODE_NUMBER)
sudo ./asl3_mapp.rb -m          # internet-monitor (mobile nodes; prompts for NODE_NUMBER)
sudo ./asl3_mapp.rb -a -d -s -w -y -i -m # All seven
sudo ./asl3_mapp.rb -h          # Help
```

`-e` is an alias for `-s` (SM-Elite).

## Options

| Option | Description |
|--------|-------------|
| `-a` | Install AllScan |
| `-d` | Install DVSwitch Server |
| `-s` | Install SM-Elite (from hardenedpenguin APT; replaces Supermon-NG) |
| `-e` | Install SM-Elite (alias for `-s`) |
| `-w` | Install SkywarnPlus-NG (from hardenedpenguin APT) |
| `-y` | Install saytime-weather-rb (Ruby saytime + weather) |
| `-i` | Install sayip-node-utils (`NODE_NUMBER` env or prompt) |
| `-m` | Install internet-monitor (mobile nodes; `NODE_NUMBER` env or prompt) |
| `-h` | Show help |

## DVSwitch (Trixie / Bookworm)

DVSwitch is installed using the official scripts from [dvswitch.org](http://dvswitch.org/trixie): **Trixie** or **Bookworm** is chosen automatically from your system’s distro codename. The DVSwitch repository is SHA-256 compliant.


## Paths

- Log: `/var/log/m_app_install.log`
- Temp: `/var/tmp/m_app_install` (removed after run)

## License

GPL-3.0-or-later (see script header).