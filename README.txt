1. Node.js 18 ya naya install karo (nodejs.org).
2. ".env.example" ki copy banao, naam rakho ".env", usme Razorpay aur notification keys daalo.
3. Is folder mein terminal kholo:  node server.js
4. Browser mein kholo:  http://localhost:3000   (index.html double-click mat karo)
5. Admin Panel:  http://localhost:3000/#admin  (Email: ekomkaar@gmail.com / Password: Farmfresh)

Data files (automatically banti hain):
- orders.json (saare orders & transactions)
- products.json (saare products)
- custom_images.json + public/uploads/ (admin se upload ki gayi images)

Razorpay Keys: Razorpay Dashboard (Test Mode) > Account & Settings > API Keys.
Webhook: Account & Settings > Webhooks > URL https://AAPKA-DOMAIN/api/webhook
Secret: wahi jo .env mein RAZORPAY_WEBHOOK_SECRET hai. Events: payment.captured, order.paid

Order Email (ekomkaar@gmail.com par):
- Google Account > Security > 2-Step Verification ON karein > App Passwords banayein
- 16-digit password ko .env mein SMTP_PASS=xxxx... mein daalein.

Auto WhatsApp Alert (Optional):
- Apne WhatsApp se +34 644 71 81 99 par "I allow callmebot to send me messages" bhejein
- Jo API key mile use .env mein WHATSAPP_API_KEY= mein daalein aur ADMIN_WHATSAPP=91... set karein.
