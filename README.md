# ismwifi
Auto-login and keep-alive tool for IIT (ISM) campus Wi-Fi on Linux.

- Runs as a persistent `systemd --user` background service.
- Automatically starts on boot / login and survives terminal closure.
- Checks Wi-Fi every 15s and authenticates immediately upon detecting `ISM-Campus-Wi-Fi`.
- Detects system sleep / suspend and re-authenticates automatically on wake.
- Probes internet health every 30s and recovers instantly if the campus gateway drops the session.
- Detects IP address changes and re-authenticates automatically.
- Re-authenticates every 60 minutes to prevent timeouts.
- Idles silently on other networks (hotspots / home Wi-Fi) without touching your Wi-Fi interface.

---

## Start

### Option 1: Direct Download

```bash
mkdir -p ~/.local/bin && curl -fsSL https://raw.githubusercontent.com/sanjib2006/ismwifi/main/ismwifi -o ~/.local/bin/ismwifi && chmod +x ~/.local/bin/ismwifi && ismwifi
```

### Option 2: Clone from GitHub

```bash
git clone https://github.com/sanjib2006/ismwifi.git
cd ismwifi
chmod +x ismwifi
./ismwifi
```

On first run, it will prompt for your admission number and password once. Credentials are saved locally in `~/.config/ismwifi/credentials` (`chmod 600`, readable only by your user).

---

## Usage

From any terminal:

```bash
# Start and enable background auto-login
ismwifi

# Stop and disable it (will not run in background or on reboot)
ismwifi kill

# Restart the background service
ismwifi restart

# Check current status (SSID, IP, service state)
ismwifi status

# View live service logs
ismwifi logs

# Log out of campus portal using saved session cookie & stop auto-login
ismwifi logout

# Update stored credentials
ismwifi config

# Uninstall service and binary
ismwifi uninstall
```

## NetworkManager dispatcher

NetworkManager can log in when the `ISM-Campus-Wi-Fi` connection profile comes
up and retry when its connectivity checks report a captive portal or limited
access. This is an alternative to the user service. The hook tries the campus
connection's DNS servers first and sends a desktop notification if `notify-send`
is available.

If you already run the user service, stop it with `ismwifi kill` before
installing the hook.

From a clone of this repository, with NetworkManager, `curl`, `dig` and
`flock` installed:

```sh
sudo install -d -m 0700 /etc/ismwifi
sudo test -e /etc/ismwifi/credentials ||
    sudo install -m 0600 /dev/null /etc/ismwifi/credentials
sudoedit /etc/ismwifi/credentials

sudo install -m 0755 networkmanager/90-ismwifi /etc/NetworkManager/dispatcher.d/
sudo install -m 0644 networkmanager/90-ismwifi-connectivity.conf /etc/NetworkManager/conf.d/
sudo nmcli general reload conf
```

Enter your admission number on the first line of `/etc/ismwifi/credentials` and
your portal password on the second line, both as plain text without quotes.
Reconnect to campus Wi-Fi to trigger the hook. If your Wi-Fi profile was
renamed, update `campus_profile` in the installed hook to match it.

The connectivity configuration applies to NetworkManager as a whole. If
you already have a working connectivity check, you can skip installing
`90-ismwifi-connectivity.conf`. With connectivity checks disabled, the hook
can still log in on connect.

View logs with `journalctl -t ismwifi -f`. To remove the hook and the supplied
connectivity configuration, run:

```sh
sudo rm -f /etc/NetworkManager/dispatcher.d/90-ismwifi \
    /etc/NetworkManager/conf.d/90-ismwifi-connectivity.conf
sudo nmcli general reload conf
```

Delete `/etc/ismwifi/credentials` as well if you no longer need the saved login.
