# My Hermes — Independent Backup

نسخة مستقلة من Hermes Agent تعمل على Android/Termux.

## التنصيب من الصفر

### 1. المتطلبات
pkg update && pkg upgrade -y
pkg install python git -y

### 2. استنساخ المشروع
git clone https://github.com/Mohamed-sbr/My-herm-backup.git ~/my_hermes
cd ~/my_hermes
pip install . --break-system-packages

### 3. إعداد البيانات
mkdir -p ~/.my_hermes_home

أنشئ ~/.my_hermes_home/.env وضع فيه:
TELEGRAM_BOT_TOKEN=YOUR_TOKEN
TELEGRAM_ALLOWED_USERS=YOUR_TELEGRAM_ID
TELEGRAM_HOME_CHANNEL=YOUR_TELEGRAM_ID
GATEWAY_ALLOW_ALL_USERS=true
GROQ_API_KEY=YOUR_GROQ_KEY
GOOGLE_API_KEY=YOUR_GOOGLE_KEY
OPENROUTER_API_KEY=YOUR_OPENROUTER_KEY

### 4. إعداد alias
echo 'alias myhermes="HERMES_HOME=~/.my_hermes_home python ~/my_hermes/cli.py --gateway setup"' >> ~/.bashrc
source ~/.bashrc

### 5. التشغيل
myhermes

### 6. في Telegram
أرسل /start ثم /sethome

## المزودون
- Gemini — النموذج الرئيسي
- Groq — fallback تلقائي
- OpenRouter — fallback ثالث
