# Complaint-box-
Any issue in group contact with admin 
from telegram import Update, ReplyKeyboardMarkup, ReplyKeyboardRemove
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ConversationHandler, ContextTypes

# --- CONFIGURATION ---
TOKEN = "8617100928:AAFJmlHu23IxEEuuR_2Zqo54Xg5IUoVGBmc"
ADMIN_ID = 8152040225  # Replace with your actual Telegram Chat ID

# Conversation States
GET_COMPLAINT = 1

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Starts the conversation and asks for the complaint."""
    await update.message.reply_text(
        "Welcome to the Official Complaint Box.\n"
        "Please describe your issue in detail. Your feedback is important to us.",
        reply_markup=ReplyKeyboardRemove()
    )
    return GET_COMPLAINT

async def receive_complaint(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Receives the complaint and forwards it to the Admin."""
    user = update.message.from_user
    complaint_text = update.message.text
    
    # 1. Notify the User
    await update.message.reply_text("Thank you. Your complaint has been recorded and sent to the administrator.")

    # 2. Forward to Admin
    admin_message = (
        f"🚨 New Complaint Received 🚨\n\n"
        f"👤 From: {user.first_name} (@{user.username})\n"
        f"🆔 User ID: {user.id}\n"
        f"📝 Message:\n{complaint_text}"
    )
    
    await context.bot.send_message(chat_id=ADMIN_ID, text=admin_message, parse_mode="Markdown")
    
    return ConversationHandler.END

async def cancel(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Cancels the conversation."""
    await update.message.reply_text("Complaint submission cancelled.")
    return ConversationHandler.END

def main():
    # Build the application
    app = Application.builder().token(TOKEN).build()

    # Define the conversation handler
    conv_handler = ConversationHandler(
        entry_points=[CommandHandler("start", start), CommandHandler("complaint", start)],
        states={
            GET_COMPLAINT: [MessageHandler(filters.TEXT & ~filters.COMMAND, receive_complaint)],
        },
        fallbacks=[CommandHandler("cancel", cancel)],
    )

    app.add_handler(conv_handler)

    print("Complaint Bot is running...")
    app.run_polling()

if name == "main":
    main()
