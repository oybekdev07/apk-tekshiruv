# APK Tahlil Telegram Bot

Bu Telegram bot APK fayllarni VirusTotal orqali tekshiradi va xavfli ruxsatlarni aniqlaydi.

## O'rnatish

### 1. Kerakli dasturlar

- Node.js 18 yoki yuqori versiya
- npm yoki yarn

### 2. Loyihani yuklab oling

\`\`\`bash
# Loyihani yuklab oling
cd my-v0-project
\`\`\`

### 3. Paketlarni o'rnating

\`\`\`bash
npm install
\`\`\`

**Agar xatolik yuz bersa (masalan `node-waf` yoki `crypto`):**

\`\`\`bash
# Eski fayllarni tozalang
rm -rf node_modules package-lock.json

# Qayta o'rnating
npm install
\`\`\`

### 4. Environment o'zgaruvchilarni sozlang

`.env.local` fayl yarating va quyidagilarni qo'shing:

\`\`\`
TELEGRAM_BOT_TOKEN=8398895387:AAFEnEZHXX11U_y5fVFyvRQBJx50keNErbg
VIRUSTOTAL_API_KEY=67e0a16c2b625836cc73a9ccba54b3fc07b6bb51e3ce731b97d65d79d5df5d86
\`\`\`

### 5. Botni ishga tushiring

**Development rejimida:**

\`\`\`bash
npm run dev
\`\`\`

Bu bot `http://localhost:3000` da ishga tushadi.

### 6. Telegram webhook sozlash

Botni Telegram bilan bog'lash uchun webhook o'rnatish kerak. Buning uchun:

**A. Vercel'ga deploy qiling (TAVSIYA ETILADI):**

1. GitHub'ga push qiling
2. Vercel.com'da import qiling
3. Environment variables qo'shing
4. Deploy qiling
5. Webhook o'rnating:

\`\`\`bash
curl -X POST "https://api.telegram.org/bot8398895387:AAFEnEZHXX11U_y5fVFyvRQBJx50keNErbg/setWebhook?url=https://sizning-domen.vercel.app/api/telegram"
\`\`\`

**B. Yoki ngrok orqali test qiling:**

\`\`\`bash
# Yangi terminal oynasida
npx ngrok http 3000

# Ngrok sizga URL beradi, masalan: https://abc123.ngrok.io
# Webhook o'rnating:
curl -X POST "https://api.telegram.org/bot8398895387:AAFEnEZHXX11U_y5fVFyvRQBJx50keNErbg/setWebhook?url=https://abc123.ngrok.io/api/telegram"
\`\`\`

### 7. Botni sinab ko'ring

Telegram'da botingizni toping va `/start` buyrug'ini yuboring!

## Bot qanday ishlaydi?

1. `/start` - Bot o'zini tanishtiradi va 5,000 so'm to'lov so'raydi
2. "To'lov qilish" - Karta rekvizitlari ko'rsatiladi
3. "To'lovni tekshirish" - To'lov tasdiqlanadi (hozircha demo rejimida)
4. APK fayl yuborish - Bot faylni VirusTotal orqali tekshiradi va natija beradi

## Muhim eslatmalar

- To'lov tizimi hozircha demo rejimida. Haqiqiy to'lov uchun Click/Payme API integratsiya qilish kerak.
- VirusTotal API bepul rejimida kuniga 500 ta so'rov cheklovi bor.
- Fayl hajmi 50MB gacha bo'lishi kerak.

## Texnologiyalar

- Next.js 16
- TypeScript
- Telegram Bot API
- VirusTotal API
# apk-tekshiruv
