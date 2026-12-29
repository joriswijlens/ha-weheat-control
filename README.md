# ha-weheat-control

Home Assistant integration with **write** access for Weheat heat pumps, built on
[weheat-control](https://github.com/joriswijlens/weheat-control). Unofficial: it uses
undocumented portal endpoints and can break at any time. Runs next to the official
(read-only) Weheat integration.

## Entities

- Switch: hot water schedule on/off
- Number: hot water target temperature (40-60 °C)
- Number: start hour of the weekly legionella cycle (day and on/off stay as set in Weheat)

## Disclaimer

**Not affiliated with or supported by Weheat. Use at your own risk.** It writes
settings to your heat pump through undocumented portal endpoints, with your own
account. Endpoints can change without notice and the integration can break at any
moment.

If your heat pump misbehaves, disable this before contacting Weheat support, and
tell them you were using it. No warranty; see `LICENSE`.

## Install

1. HACS → Custom repositories → add this repo as *Integration*.
2. Install **Weheat Control**, restart Home Assistant.
3. Settings → Devices & services → Add integration → *Weheat Control*, and sign in with your
   Weheat portal account. If the password changes, Home Assistant asks for the new one.

Requires Home Assistant 2026.2 or newer.

## Development

```
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python pytest-homeassistant-custom-component \
  "weheat-control @ git+https://github.com/joriswijlens/weheat-control@v0.1.3"
.venv/bin/python -m pytest
```

Not yet tested against a real Blackbird.
