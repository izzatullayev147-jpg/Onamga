ONAJONIMGA — YANGILANGAN SAYT VA SMS SERVER

PAPKALAR
- frontend/: GitHub Pages saytining fayllari
- sms-server/: SMS yuboradigan Node.js server

1) FRONTEND
frontend papkasidagi index.html, style.css, app.js fayllarini GitHub repo ildiziga yuklang (eski index.html va style.css o‘rniga).
GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root).

2) SMS SERVER
sms-server papkasini Render kabi Node.js hostingga joylang.
Build command: npm install
Start command: npm start

Server hostingida quyidagi Environment Variables ni kiriting:
ESKIZ_EMAIL = Eskiz akkauntingiz emaili
ESKIZ_PASSWORD = Eskiz akkauntingiz paroli
SMS_PHONE = SMS keladigan O‘ZINGIZNING raqamingiz, xalqaro formatda, faqat raqamlar
FRONTEND_ORIGIN = https://izzatullayev147-jpg.github.io

Telefon raqamingizni GitHub kodiga yoki ommaviy joyga yozmang. Uni faqat server hostingidagi Environment Variables ichiga kiriting.
Eskiz akkaunti va SMS yuborish balansi/tasdiqlangan jo‘natuvchi sozlamalari talab qilinishi mumkin.

3) FRONTEND API MANZILI
frontend/app.js ichidagi SMS_API_URL qiymatini Render bergan haqiqiy server URLiga almashtiring.
Masalan: https://your-service.onrender.com

SMS matni:
Onangizga telefon qilib, uni tabriklang!!!!

ESLATMA
Hozircha SMS yuborish avtomatik ishlamaydi: serverni joylash, Eskiz ma’lumotlarini kiritish va SMS_API_URL ni haqiqiy URLga almashtirish kerak.
