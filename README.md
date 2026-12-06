import telebot
import psutil
import time
from telebot.types import ReplyKeyboardMarkup, KeyboardButton

API_TOKEN = '8944102823:AAG5eT14GLa3kJeBd_M4ERutNuK7Jx7RXDc'

bot = telebot.TeleBot(API_TOKEN)


def gen_markup():
    markup = ReplyKeyboardMarkup(resize_keyboard=True, row_width=2)

    markup.add(
        KeyboardButton("RAM"),
        KeyboardButton("CPU"),
        KeyboardButton("PROCESSES"),
        KeyboardButton("DISK"),
    )

    return markup


@bot.message_handler(commands=['start'])
def send_welcome(message):
    bot.reply_to(
        message,
        "Привет! Я RTX5060. Я помогу проверить твой компьютер. С чего начнём?",
        reply_markup=gen_markup()
    )


@bot.message_handler(func=lambda message: True)
def monitor(message):

    if message.text == "RAM":
        ram = psutil.virtual_memory()
        bot.reply_to(message, f"Использование RAM: {ram.percent}%")

    elif message.text == "CPU":
        cpu = psutil.cpu_percent(interval=1)
        bot.reply_to(message, f"Загрузка CPU: {cpu}%")

    elif message.text == "PROCESSES":
        process_count = len(list(psutil.process_iter()))
        bot.reply_to(message, f"Количество процессов: {process_count}")

    elif message.text == "DISK":
        disk = psutil.disk_usage('/')
        bot.reply_to(
            message,
            f"Всего: {disk.total // (1024**3)} ГБ\n"
            f"Использовано: {disk.used // (1024**3)} ГБ\n"
            f"Свободно: {disk.free // (1024**3)} ГБ"
        )
bot.infinity_polling()
