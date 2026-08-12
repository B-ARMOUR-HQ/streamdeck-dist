# streamdeck-dist

Public **downloads** for the Stream Deck Wireless Bridge. This repo holds no
source — it exists so the Raspberry Pi and Windows PCs can fetch installers and
the built receiver with no authentication.

Everything ships as **GitHub Releases**, published automatically by CI in the
private source repo (`B-ARMOUR-HQ/streamdeck`) when a version tag is pushed.
Each release carries three assets:

| Asset | Used by |
|---|---|
| `install_pi.sh` | The Pi one-command installer |
| `streamdeck-pi.tar.gz` | The Pi bridge application |
| `StreamDeckReceiver.exe` | The Windows receiver (tray app) |

## Install the Pi

```bash
curl -fsSL https://github.com/B-ARMOUR-HQ/streamdeck-dist/releases/latest/download/install_pi.sh | sudo INSTALL_TAILSCALE=1 bash
```

Full walkthrough lives in the private repo at `docs/PI_SETUP.md`.

> Don't commit build files here by hand — CI publishes them as releases.
