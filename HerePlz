# Shioaji 模擬環境連線異常（匿名化）

客服您好，我在 macOS Apple Silicon 的原生 Python 環境測試 Shioaji 模擬登入，連續兩次失敗。尚未成功登入，因此沒有發出任何委託或產生交易紀錄。

## 環境

- 系統：macOS（Apple Silicon）
- Python：3.12.2
- Shioaji：1.5.6
- 模式：`simulation=True`（非正式環境）
- 測試時間：台灣時間 2026-07-13 約 11:19、11:24（週一，服務時間內）

## 已確認事項

- 已完成證券 API 線上簽署。
- API Key 與 Secret Key 已由本機 `.env` 成功讀取；報告不附帶任何金鑰。
- 本機至 Shioaji 行情伺服器 TCP 80 埠可建立基礎連線。
- `shioaji server start` 與 Python 原生 `Shioaji(simulation=True).login(...)` 均複現相同問題。

## 匿名化錯誤紀錄

### 嘗試一：Python 原生登入

```text
SDK NOTICE [REDACTED_TIME] solClient.c:10959
Connect attempt for host '[SHIOAJI_MARKET_ENDPOINT]:80'
for session '[REDACTED_SESSION]'
connection 'tcp_TxRx' local address '[REDACTED_LOCAL_ADDRESS]'
timed out

SDK NOTICE [REDACTED_TIME] solClient.c:10959
Connect attempt for host '[SHIOAJI_MARKET_ENDPOINT]:80'
for session '[REDACTED_SESSION]'
connection 'tcp_TxRx' local address '[REDACTED_LOCAL_ADDRESS]'
timed out

shioaji.ShioajiConnectionError: login: connection error
```

### 嘗試二：官方 CLI server

```text
Loaded environment variables from .env file
shioaji 1.5.6

SDK NOTICE [REDACTED_TIME] solClient.c:10959
Connect attempt for host '[SHIOAJI_MARKET_ENDPOINT]:80'
for session '[REDACTED_SESSION]'
connection 'tcp_TxRx' local address '[REDACTED_LOCAL_ADDRESS]'
timed out

SDK NOTICE [REDACTED_TIME] solClient.c:10959
Connect attempt for host '[SHIOAJI_MARKET_ENDPOINT]:80'
for session '[REDACTED_SESSION]'
connection 'tcp_TxRx' local address '[REDACTED_LOCAL_ADDRESS]'
timed out

Error: Authentication failed: Shioaji connect error
```

請協助確認模擬環境的行情會話端點是否有異常，或是否對我的帳戶、API Key 權限、來源地區 / 網路存在額外限制。謝謝。
