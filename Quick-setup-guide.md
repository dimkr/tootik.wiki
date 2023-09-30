## Overview

To install tootik, you need to:

* Get a server and point a domain to it
* Generate a valid HTTPS certificate (we're using a free [Let's Encrypt](https://letsencrypt.org/) certificate) and a Gemini certificate
* Manually run tootik on your server (we're using a [prebuilt](https://github.com/dimkr/tootik/pkgs/container/tootik) image)
* Verify that the Gemini frontend is accessible and works
* Verify that federation works in both directions
* Stop tootik and configure your machine to keep it running at all times

## Steps

1. Set up a server with a public address; preferably, both IPv4 and IPv6.

The $5/mo nodes at [Linode](https://www.linode.com/lp/refer/?r=2e06503874831fe7912dc300e1e6f759e7944ea1) (**disclaimer: referral link**) should be more than enough to run tootik, but this guide should work on any [Debian](https://www.debian.org/) 11 or 12 machine. (If you wish to help fund the development of tootik, use the referral link. Thank you!)

2. Register a domain and make sure your domain points to the server. Wait until `getent hosts $domain` or `nslookup $domain` returns the server's public address.

[gen.xyz](https://gen.xyz/number) offers cheap domains but you can use any domain as long as it's not blocked by other ActivityPub-compatible servers or has bad reputation.

**In every command that appears in this guide, replace `$domain` with your domain** or simply run `domain=` followed by your domain now.

3. Install [Certbot](https://certbot.eff.org/) and generate a HTTPS certificate for federation:

```
apt update
apt install snapd
snap install --classic certbot
ln -s /snap/bin/certbot /usr/bin/certbot
certbot certonly --standalone
```

4. Create a directory for tootik files and copy the certificate:

```
mkdir /tootik-cfg
cp /etc/letsencrypt/live/*/fullchain.pem /tootik-cfg/https-cert.pem
cp /etc/letsencrypt/live/*/privkey.pem /tootik-cfg/https-key.pem
```

5. Create a post-renewal hook that updates the copied certificate on renewal:

```
cat << EOF > /etc/letsencrypt/renewal-hooks/deploy/tootik.sh
#!/bin/sh

cp -f /etc/letsencrypt/live/*/fullchain.pem /tootik-cfg/https-cert.pem
cp -f /etc/letsencrypt/live/*/privkey.pem /tootik-cfg/https-key.pem
EOF
chmod 755 /etc/letsencrypt/renewal-hooks/deploy/tootik.sh
```

tootik monitors these files for changes and should restart its HTTPS listener automatically every time the certificate is renewed and the hook replaces the files.

6. Generate a self-signed TLS certificate for the Gemini frontend

```
openssl ecparam -name prime256v1 -genkey -out /tmp/ec.pem
openssl req -new -x509 -key /tmp/ec.pem -sha256 -nodes -subj "/CN=$domain" -out /tootik-cfg/gemini-cert.pem -keyout /tootik-cfg/gemini-key.pem -days 3650
```

7. Download the [Garden Fence](https://github.com/gardenfence/blocklist) blocklist:

```
curl -L https://github.com/gardenfence/blocklist/raw/main/gardenfence-mastodon.csv > /tootik-cfg/gardenfence-mastodon.csv
```

8. Create a separate directory for the tootik database and run tootik:

```
mkdir /tootik-data
chown -R 1000:1000 /tootik-cfg /tootik-data
apt install podman
podman run --rm -p 443:8443 -p 1965:8965 -p 70:8070 -p 79:8079 -v /tootik-cfg:/tootik-cfg -v /tootik-data:/tootik-data ghcr.io/dimkr/tootik:latest -domain $domain -blocklist /tootik-cfg/gardenfence-mastodon.csv -cert /tootik-cfg/https-cert.pem -key /tootik-cfg/https-key.pem -gemcert /tootik-cfg/gemini-cert.pem -gemkey /tootik-cfg/gemini-key.pem -db /tootik-data/db.sqlite3
```

To disable Gopher support, drop `-p 70:8070`.
To disable Finger support, drop `-p 79:8079`.

To use a development build of tootik instead of a release, replace `ghcr.io/dimkr/tootik:latest` with `ghcr.io/dimkr/tootik:edge`. Use `latest` if unsure and remember which one you used, because it's not a good idea to switch from `edge` to `latest` later (i.e. a fresh development build of tootik can change the database schema and make it incompatible with the latest release).

We use a separate directory for the database because tootik monitors the directory that contains the HTTPS certificate and the directory that contains the blocklist for changes, so it can reload these files when they get replaced or modified. The database changes often, so putting the database in the same directory as the files tootik monitors for changes can result in many wakeups and increased CPU usage.

**tootik writes logs to stderr. Keep this shell open for troubleshooting purposes, and continue in another.**

9. Verify that tootik is accessible over HTTPS:

```
curl -v https://$domain
```

Output should contain:

```
< HTTP/2 301 
< location: gemini://$domain
```

10. Verify that tootik is accessible over Gemini, with any Gemini client.

If you have a graphical web browser and a Gemini client that configures itself as the default handler for gemini:// URLs, opening https://$domain through the web browser should display a popup that asks you to use the Gemini client instead. Otherwise, fire up your Gemini client and navigate to gemini://$domain.

11. Register by creating a client certificate or clicking "Sign in" and use "Find user" to verify that your instance is able to "discover" users on other servers.

Once a user is discovered, you can follow this user and your instance should start receiving new posts by this user. They should appear under your user's inbox ("My radio") and under the federated feed ("FOMO from outer space"; this page is cached and may not show new posts immediately, if you already viewed it).

**If you don't see any posts, check tootik's output.**

If certificate validation fails for all outgoing requests, try to update CA certificates using `apt update && apt-get install --only-upgrade ca-certificates` and synchronize the server's clock using `apt install systemd-timesyncd && timedatectl set-ntp true`.

12. Repeat the same check in the other direction: try to search for your user in your tootik instance (`$user@$domain`) from another ActivityPub-compatible server, then follow it and check if the other server receives new posts by your tootik user.

**If you don't see any posts, check tootik's output.**

13. Ask tootik to stop using CTRL+c and wait.

14. Add a systemd unit for tootik, to make it run at startup, restart it if it crashes, and save its log on disk (with log rotation):

```
cat << EOF > /etc/systemd/system/tootik.service
[Unit]
Description=tootik
After=network.target

[Service]
ExecStart=podman run --rm -p 443:8443 -p 1965:8965 -p 70:8070 -p 79:8079 -v /tootik-cfg:/tootik-cfg -v /tootik-data:/tootik-data ghcr.io/dimkr/tootik:latest -domain $domain -blocklist /tootik-cfg/gardenfence-mastodon.csv -cert /tootik-cfg/https-cert.pem -key /tootik-cfg/https-key.pem -gemcert /tootik-cfg/gemini-cert.pem -gemkey /tootik-cfg/gemini-key.pem -db /tootik-data/db.sqlite3
Restart=always

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable tootik
systemctl start tootik
```

Now you can view tootik logs using `journalctl`, e.g.:

```
journalctl -u tootik -S '5 minutes ago' -f
```

To stop tootik:

```
systemctl stop tootik
```

To start tootik:

```
systemctl start tootik
```

To check the tootik version:

```
podman run --rm ghcr.io/dimkr/tootik:latest -version
```

To update and restart tootik:

```
podman pull ghcr.io/dimkr/tootik:latest
systemctl restart tootik
```

## Running tootik without a container

For development and debugging, you might find it easier to run tootik directly on the host, without a container. This makes it easier to build tootik with changes you want to test, then deploy the changes by uploading a single executable to the server.

Go get started, a prebuilt static executable of the latest release can be obtained using:

```
curl -L https://github.com/dimkr/tootik/releases/latest/download/tootik -o /usr/local/bin/tootik
```

Then, to run this static executable as an unprivileged user:

```
useradd -mr tootik
chown -R tootik:tootik /tootik-cfg /tootik-data
cat << EOF > /etc/systemd/system/tootik.service
[Unit]
Description=tootik
After=network.target

[Service]
ExecStart=tootik -domain $domain -addr :443 -gemaddr :1965 -gopheraddr :70 -fingeraddr :79 -blocklist /tootik-cfg/gardenfence-mastodon.csv -cert /tootik-cfg/https-cert.pem -key /tootik-cfg/https-key.pem -gemcert /tootik-cfg/gemini-cert.pem -gemkey /tootik-cfg/gemini-key.pem -db /tootik-data/db.sqlite3
User=tootik
Group=tootik
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
Restart=always

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl restart tootik
```