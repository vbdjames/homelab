# Scanning Runbook: Epson FF-680W → Paperless

| | |
|---|---|
| Scanner | Epson FF-680W, sheet feeder only (no flatbed) |
| Network name | `EPSONFC85CC.lan` (known only to Pi-hole) |
| Address | `192.168.1.10`, assigned by Pi-hole DHCP |
| Linux driver | SANE `epsonds`. It also answers over WSD (`airscan`), but not eSCL |
| Goes to | `https://paperless.fiddlestick.org`, owned by `admin` |

## Scan a document

On polychrest or sophie:

1. Turn on the scanner and load the pages.
2. In NAPS2, choose **Epson to Paperless** and click **Scan**.

NAPS2 saves a PDF to `~/Scans/to-paperless`. A background job uploads it within
about three minutes, then moves it to `~/Scans/uploaded`. If Paperless can't be
reached, the PDF waits and is retried. Paperless does the text recognition.

## Set up a computer

The dotfiles repo installs NAPS2, the scan profile and the upload job. See
"Scanning to Paperless" in its
[runbook](https://github.com/vbdjames/dotfiles/blob/main/RUNBOOK.md).

The upload job uses the `admin` account's API token. To see it, sign in to
Paperless as `admin` and open **My Profile**. Don't regenerate it: every computer
that uploads would stop working until it had the new one.

## Troubleshooting

**The scanner isn't found**

```bash
getent hosts EPSONFC85CC.lan
scanimage -L
```

If the first command prints nothing, the computer probably isn't using Pi-hole for
DNS. Look for a DNS server that was set by hand:

```bash
resolvectl dns
```

Only `192.168.1.161` should be listed for the Wi-Fi or Ethernet connection.

**Scans don't reach Paperless**

```bash
ls ~/Scans/to-paperless
journalctl --user -u paperless-upload -n 20
```

- `401`: the token is wrong or was regenerated.
- `413`: the file is over the 64 MB limit set in `infrastructure/paperless/paperless.yaml`.
- `Uploaded`, but not in Paperless: check **File Tasks** in Paperless for an import error.

## Older script

`scripts/scan-to-paperless.sh` scans and uploads in one command. It needs
`PAPERLESS_TOKEN` to be set. Always give it a source, because it defaults to a
flatbed this scanner doesn't have:

```bash
scripts/scan-to-paperless.sh --source "ADF Duplex"
```
