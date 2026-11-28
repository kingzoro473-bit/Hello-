gunicorn>=22.0,<24# ClawScan Trading Signal Agent — starter version

This is a **signal and alert relay**, not an auto-trader. It does not place orders and does not require Delta Exchange API credentials.

## What it does

1. A TradingView Pine indicator checks the chart for:
   - 20/50 EMA trend alignment
   - RSI momentum confirmation
   - Prior-range breakout, or a confirmed pivot liquidity sweep
   - ATR-based stop and R-multiple targets
2. TradingView sends a JSON webhook when a candle closes with a signal.
3. This FastAPI service validates a private URL token and forwards the signal to Telegram.

Use the indicator on a Delta Exchange crypto chart for crypto signals and on a supported forex chart (for example, an OANDA/FX feed) for forex signals. The forex chart data comes from that chart provider, **not** from Delta Exchange.

## 1. Install and run locally

Requires Python 3.10+.

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Copy `.env.example` to `.env`, create a long random `WEBHOOK_TOKEN`, and set Telegram credentials if you want Telegram delivery. Then load the variables into your shell (or use a local dotenv runner of your choice) and start:

```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```

For a local-only test, expose the service through a trusted HTTPS tunnel. TradingView accepts webhook URLs on ports 80/443 and requires 2FA to be enabled on your TradingView account. Do not put exchange API keys, passwords, or other credentials in TradingView alert messages.

## 2. Deploy for always-on alerts

The included `render.yaml` is a Render Blueprint starter:
1. Create a Render account and create a new Blueprint from this folder/repository.
2. Deploy the service.
3. In the service environment, set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`.
4. Copy the generated `WEBHOOK_TOKEN` from the service environment.
5. Your webhook URL is `https://YOUR-SERVICE.onrender.com/webhook/YOUR_WEBHOOK_TOKEN`.

Keep the webhook token private. Rotate it if exposed. Do not share your Render dashboard or Telegram bot token.

## 3. Create Telegram delivery

1. In Telegram, open `@BotFather`, create a bot, and copy its token.
2. Open your new bot and press Start.
3. Obtain your chat ID using a trusted Telegram bot/API method, then set both values as Render environment variables.
4. Redeploy/restart the service.

## 4. Add the TradingView indicator

1. Open TradingView and open Pine Editor.
2. Paste `tradingview_signal.pine` and select **Add to chart**.
3. Choose a timeframe (start with 15m or 1h for testing).
4. Create an alert.
5. For condition, select this indicator and **Any alert() function call**.
6. Enable **Webhook URL** and paste your HTTPS URL from step 2.
7. Save the alert. The indicator sends JSON only after a candle closes.

Create separate alerts for each symbol/timeframe you want monitored. Test with paper trading first.

## Signal logic and limitations

- BUY: fast EMA above slow EMA, close above fast EMA, RSI >= 55, and either a close crossing above the prior lookback high or a pivot-low sweep/reclaim.
- SELL: inverse conditions, RSI <= 45, and either a close crossing below the prior lookback low or a pivot-high sweep/rejection.
- Stop: 1.5 ATR from signal close by default.
- Targets: configurable R multiples (default 1R and 2R).
- These are educational baseline rules, not a validated profitable strategy. They can produce false signals in sideways markets and may behave differently across assets/timeframes.
- Entry is the signal candle close, not a guaranteed executable fill. Account for spread, fees, slippage, funding and gaps.
- This starter does not calculate position size, liquidation price, margin requirements, or account-specific risk.
- Do not use leverage based only on the alert. Backtest, forward-test and paper trade before risking funds.

## Delta Exchange API (optional future extension)

For Delta-specific market data, use the official India API documentation:
https://docs.delta.exchange/

The documented India REST base is `https://api.india.delta.exchange`; public WebSocket market feeds are documented at `wss://public-socket.india.delta.exchange`. Read the current API docs before adding an integration. Start with public market data only. If private account access is later added, use read-only API permissions first. Never paste API secrets into this project, TradingView, Telegram, or chat.

## Troubleshooting

- `401 Invalid webhook token`: URL path token does not match `WEBHOOK_TOKEN`.
- No Telegram message: verify bot token/chat ID and press Start in the bot chat.
- No signal: confirm alert condition is **Any alert() function call**, the chart has enough history, and the candle meets all filters.
- TradingView webhook not delivered: inspect the alert log's webhook status. Use HTTPS and port 443; webhook delivery can occasionally fail.


## WhatsApp setup (Twilio Sandbox test mode)

1. Create/sign in to a Twilio account and open **Try out WhatsApp** in the Twilio Console.
2. Activate the test environment. Twilio displays a shared WhatsApp sender and a unique join code.
3. From the WhatsApp number that should receive alerts, send `join <your sandbox code>` to the sandbox number. Wait for the join confirmation.
4. In Render → your service → Environment, add:
   - `TWILIO_ACCOUNT_SID`: Account SID from Twilio Console
   - `TWILIO_AUTH_TOKEN`: Auth Token from Twilio Console (keep secret)
   - `WHATSAPP_FROM`: `whatsapp:` plus the sender shown by Twilio
   - `WHATSAPP_TO`: `whatsapp:` plus your number in international format, e.g. `whatsapp:+91...`
   - `WEBHOOK_TOKEN`: a long random secret
5. Save and redeploy. Check the service root URL; `whatsapp_configured` should be `true`.
6. Sandbox sessions expire after three days; rejoin when required. Sandbox is for testing, not production. For ongoing production alerts, register an approved WhatsApp sender and use the applicable WhatsApp Business Platform rules and pricing.

Never share your Twilio Auth Token or webhook token in chat. Enter them only in the provider's secure dashboard. The app sends outbound signal alerts only; it does not place exchange orders.
