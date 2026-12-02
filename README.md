# dahai80/homebrew-tap

Homebrew tap for dahai80 tools.

## Install fusion-link

```bash
brew install dahai80/tap/fusion-link
```

fusion-link is the device-side connection daemon of the [Fusion](https://github.com/dahai80/fusion-link) local-first ecosystem.

## Install fusion-channel

```bash
brew install dahai80/tap/fusion-channel
```

fusion-channel is the unified messaging channel access layer of the [Fusion](https://github.com/dahai80/fusion-channel) ecosystem — webhook verification, outbox retry, dedup, archiving, interactive cards, and identity mapping across SMS/IM/email providers. Installs into an isolated venv (Python 3.12, Rust-built cryptography/pydantic-core from sdist) and exposes the `fusion-channel` diagnostics CLI:

```bash
fusion-channel version
fusion-channel check-config channels.yaml
fusion-channel test-connection channels.yaml <channel_id>
```
