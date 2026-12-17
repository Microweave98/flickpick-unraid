# FlickPick for Unraid

FlickPick is a private, self-hosted movie matching app for households and friends.
Swipe. Match. Watch.

- Jellyfin and Plex movie libraries
- Genre filters, adaptive movie suggestions, super likes and group polls
- Invitation-only family accounts and session-code guest access
- Optional TMDB discovery and Seerr requests

Docker image: [bweaver98/flickpick](https://hub.docker.com/r/bweaver98/flickpick).
This repository contains the Unraid installation template, not the FlickPick
application source or any server data.

## Install on Unraid

After the Community Applications listing is approved, search for FlickPick
in Apps and install it. Before approval, you can test the supplied XML using
the Unraid Docker template selector (copy a local copy named
`my-FlickPick-Template.xml` into `/boot/config/plugins/dockerMan/templates-user/`).

| Setting | Default |
| --- | --- |
| Repository | `bweaver98/flickpick:latest` |
| Network | Bridge |
| Web UI host port | `8098` |
| Web UI container port | `8080` |
| Appdata host directory | `/mnt/user/appdata/flickpick/data` |
| Appdata container directory | `/data` (read/write) |

Use a different name, host port and appdata directory when testing beside an
existing FlickPick installation. Never point two containers at the same database.

Open the container WebUI on your trusted private LAN and complete the first-run
browser wizard. Select your media server and enter its reachable connection
details. TMDB and Seerr are optional. Create your owner account and configure
local HTTP or HTTPS as appropriate. Do not expose first-run setup publicly.
Then invite household members from Family.

The container runs as UID 10001. The appdata directory must be writable by
that user. If a new installation reports a permissions error, stop the new
container, then make only its own appdata directory writable by UID 10001.
For a fresh directory at the default path:
```sh
mkdir -p /mnt/user/appdata/flickpick/data
chown 10001 /mnt/user/appdata/flickpick/data
chmod 750 /mnt/user/appdata/flickpick/data
```
Adapt the path for a test install. Do not run recursive permission changes
against the whole appdata share. Do not expose the database backups or service
credentials.

## Updates

Use the Unraid Docker update button for the `latest` image. Preserve the existing
`/data` host mapping and any required legacy environment variables. Back up appdata
and configuration before updating. If the setup wizard unexpectedly returns, stop
and verify the data volume before creating another account.

## Support

Open an [issue](https://github.com/Microweave98/flickpick-unraid/issues) with the
FlickPick version, media server type, and a description of the problem. Remove
API keys, tokens, credentials, setup codes, private addresses and invitation
links from logs before posting.

## Maintainer checklist

This scaffold assumes the public GitHub repository will be named
`Microweave98/flickpick-unraid` with default branch `main`. If either changes, update
the raw icon path, TemplateURL, Project, Support, and repository profile URLs.
Before submission, verify the public image tag, confirm the existing MIT license, and test the
template on a clean Unraid instance including write permissions and an update
that preserves the setup. Do not upload runtime appdata or .env files.
Use https://ca.unraid.net/submit to validate, scan and submit for review.
