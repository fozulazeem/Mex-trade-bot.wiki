Welcome to the Mex-trade-bot wiki!
import os
import time
import requests
import ccxt
import pandas as pd
import pandas_ta as ta

# Environment Variables se Keys read karein
TELEGRAM_BOT_TOKEN = os.getenv('TELEGRAM_BOT_TOKEN')
TELEGRAM_CHAT_ID = os.getenv('TELEGRAM_CHAT_ID')

EXCHANGES_TO_SCAN = ['binance', 'bybit', 'mexc']
SYMBOLS = ['BTC/USDT', 'ETH/USDT', 'SOL/USDT']
TIMEFRAME = '1h'
CANDLE_LIMIT = 100

RSI_PERIOD = 14
RSI_OVERSOLD = 30
RSI_OVERBOUGHT = 70


def send_telegram_signal(message: str):
    if not TELEGRAM_BOT_TOKEN:
        print("\n--- [PREVIEW SIGNAL ALERT] ---")
        print(message)
        print("------------------------------\n")
        return

    url = f"https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}/sendMessage"
    payload = {
        "chat_id": TELEGRAM_CHAT_ID,
        "text": message,
        "parse_mode": "Markdown"
    }
    try:
        response = requests.post(url, json=payload, timeout=10)
        response.raise_for_status()
        print("✅ Telegram alert sent successfully!")
    except Exception as e:
        print(f"❌ Telegram Error: {e}")


def fetch_market_data(exchange_name: str, symbol: str, timeframe: str, limit: int):
    try:
        exchange_class = getattr(ccxt, exchange_name)
        exchange = exchange_class({'enableRateLimit': True, 'timeout': 10000})
        ohlcv = exchange.fetch_ohlcv(symbol, timeframe=timeframe, limit=limit)
        df = pd.DataFrame(ohlcv, columns=['timestamp', 'open', 'high', 'low', 'close', 'volume'])
        df['timestamp'] = pd.to_datetime(df['timestamp'], unit='ms')
        return df
    except Exception as e:
        print(f"⚠️ Error ({exchange_name.upper()} - {symbol}): {e}")
        return None


def calculate_indicators(df: pd.DataFrame):
    df['RSI'] = ta.rsi(df['close'], length=RSI_PERIOD)
    macd = ta.macd(df['close'], fast=12, slow=26, signal=9)
    df['MACD'] = macd['MACD_12_26_9']
    df['MACD_signal'] = macd['MACDs_12_26_9']
    return df


def generate_signal(df: pd.DataFrame, exchange_name: str, symbol: str):
    latest = df.iloc[-1]
    previous = df.iloc[-2]
    
    close_price = latest['close']
    rsi = latest['RSI']
    macd = latest['MACD']
    macd_signal = latest['MACD_signal']
    prev_macd = previous['MACD']
    prev_macd_signal = previous['MACD_signal']
    
    signal = "NEUTRAL"
    confidence = "Low"
    reason = "No condition met."

    if rsi < RSI_OVERSOLD or (prev_macd < prev_macd_signal and macd > macd_signal):
        signal = "BUY (LONG)"
        confidence = "High" if rsi < RSI_OVERSOLD and macd > macd_signal else "Medium"
        reason = f"RSI oversold ({rsi:.1f}) ya MACD bullish crossover."
    elif rsi > RSI_OVERBOUGHT or (prev_macd > prev_macd_signal and macd < macd_signal):
        signal = "SELL (SHORT)"
        confidence = "High" if rsi > RSI_OVERBOUGHT and macd < macd_signal else "Medium"
        reason = f"RSI overbought ({rsi:.1f}) ya MACD bearish crossover."

    stop_loss = round(close_price * 0.98, 2) if "BUY" in signal else round(close_price * 1.02, 2)
    take_profit = round(close_price * 1.04, 2) if "BUY" in signal else round(close_price * 0.96, 2)

    return {
        "exchange": exchange_name.upper(),
        "symbol": symbol,
        "signal": signal,
        "price": close_price,
        "rsi": round(rsi, 2),
        "confidence": confidence,
        "reason": reason,
        "stop_loss": stop_loss,
        "take_profit": take_profit
    }


def run_scanner():
    print("🚀 Crypto Signal Bot is Running 24/7 on Cloud...")
    last_sent_signals = {}

    while True:
        for exchange_name in EXCHANGES_TO_SCAN:
            for symbol in SYMBOLS:
                df = fetch_market_data(exchange_name, symbol, TIMEFRAME, CANDLE_LIMIT)
                if df is None or df.empty:
                    continue

                df = calculate_indicators(df)
                signal_data = generate_signal(df, exchange_name, symbol)
                
                candle_time = df.iloc[-1]['timestamp']
                tracking_key = f"{exchange_name}_{symbol}_{candle_time}"

                if signal_data['signal'] != "NEUTRAL" and tracking_key not in last_sent_signals:
                    last_sent_signals[tracking_key] = True

                    alert_text = (
                        f"🚨 *CRYPTO TRADING SIGNAL* 🚨\n\n"
                        f"🏦 *Exchange:* `{signal_data['exchange']}`\n"
                        f"📊 *Pair:* `{signal_data['symbol']}`\n"
                        f"🎯 *Action:* *{signal_data['signal']}*\n"
                        f"💵 *Price:* `${signal_data['price']:,.2f}`\n"
                        f"🔥 *Confidence:* {signal_data['confidence']}\n"
                        f"📈 *RSI:* {signal_data['rsi']}\n\n"
                        f"🎯 *Take Profit:* `${signal_data['take_profit']:,.2f}`\n"
                        f"🛑 *Stop Loss:* `${signal_data['stop_loss']:,.2f}`\n\n"
                        f"💡 *Reason:* {signal_data['reason']}"
                    )
                    send_telegram_signal(alert_text)

                time.sleep(1)

        time.sleep(60)


if __name__ == "__main__":
    run_scanner()