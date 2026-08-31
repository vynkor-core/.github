# Vynkor

**Your personal cloud. One kernel, any language, any device.**

A tiny Rust daemon (`vyn`) that turns a laptop into a private cloud. Plugins — AI, storage, automations — run as isolated processes over Unix sockets. Your phone becomes a remote device. No vendor, no cloud account.

## Ecosystem

| Repo | Binary | What it does |
|---|---|---|
| [**vynkor**](https://github.com/vynkor-core/vynkor) | `vyn` | Plugin kernel — process supervisor, IPC router (UDS), REST/WebSocket + JWT |
| [**vynkor-wire**](https://github.com/vynkor-core/vynkor-wire) | — | Wire protocol — framing, MAC, Protobuf types. Single source of truth |
| [**vynkor-manager**](https://github.com/vynkor-core/vynkor-manager) | `vynm` | Plugin manager — installs/updates from registries via signed artifacts + drop-ins |
| [**vynkor-sdk**](https://github.com/vynkor-core/vynkor-sdk) | — | Rust SDK — `Plugin` trait + async client (UDS/WebSocket) |
| [**vynkor-sdk-cpp**](https://github.com/vynkor-core/vynkor-sdk-cpp) | — | C++ SDK — `Plugin` + client, parity with Rust |
| [**vynkor-sdk-python**](https://github.com/vynkor-core/vynkor-sdk-python) | — | Python SDK — `Plugin` + asyncio client, parity with Rust |
| [**vynkor-plugins**](https://github.com/vynkor-core/vynkor-plugins) | — | Official plugins and registry index consumed by `vynm` |
| [**vynkor-client-android**](https://github.com/vynkor-core/vynkor-client-android) | — | Android companion — phone as remote device (`my-phone.*` over WebSocket) |
| [**vynkor-web**](https://github.com/vynkor-core/vynkor-web) | — | Web control panel — marketplace, devices, plugin controls |

One config `~/.config/vyn/config.yaml` for both `vyn` and `vynm`. Plugins in `~/.local/lib/vyn/plugins/`, socket at `$XDG_RUNTIME_DIR/vyn.sock`.

## Quick start

```bash
cargo install vynkor           # provides `vyn`
vyn start
cargo install vynkor-manager   # provides `vynm`
vynm search ai
```

## Docs

- Kernel: [vynkor/README](https://github.com/vynkor-core/vynkor)
- Protocol: [vynkor-wire/proto](https://github.com/vynkor-core/vynkor-wire/blob/main/proto/vynkor_protocol.proto)
- Authoring plugins: [vynkor-plugins/docs/PLUGIN_AUTHORING.md](https://github.com/vynkor-core/vynkor-plugins/blob/main/docs/PLUGIN_AUTHORING.md)
- Product layout: [VYN_PRODUCT_LAYOUT.md](https://github.com/vynkor-core/vynkor/blob/main/docs/VYN_PRODUCT_LAYOUT.md)
