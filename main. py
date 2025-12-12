import os
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, filters, ContextTypes

TOKEN = os.getenv("TOKEN")  # Railway env variable से token मिलेगा

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("Hii! Priyanka AI Bot Online है 😊")

async def reply(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text

    # Simple reply
    await update.message.reply_text(f"आपने कहा: {text}")

def main():
    app = ApplicationBuilder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.TEXT, reply))

    app.run_polling()

if __name__ == "__main__":
    main()
