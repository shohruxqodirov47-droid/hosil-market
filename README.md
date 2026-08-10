# HOSIL — oziq-ovqat bozori

Bu papkada saytning to'liq kodi bor: `index.html`. Uni istalgan hostingga
(Firebase Hosting, Vercel, Netlify) yuklashingiz mumkin, yoki hozircha
ikki marta bosib brauzerda ochib ko'rishingiz mumkin.

Google orqali kirish va ma'lumotlarni saqlash Firebase orqali ishlaydi.
Sayt ishlashi uchun Firebase konsolida 3 ta narsani albatta sozlang:

## 1. Google Sign-In'ni yoqing
Firebase Console → loyihangiz (`market-uz-97480`) → **Authentication**
→ **Sign-in method** → **Google** → **Enable** qiling.

## 2. Firestore bazasini yarating
Firebase Console → **Firestore Database** → **Create database** →
istalgan hudud (masalan `eur3` yoki `asia-south1`) tanlang.

Keyin **Rules** bo'limiga o'tib, quyidagini joylashtiring va **Publish**
qiling (bu — hamma o'qiy oladi, faqat tizimga kirganlar yoza oladi
degan ma'noni bildiradi):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /products/{doc} {
      allow read: if true;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null && request.auth.uid == resource.data.ownerUid;
    }
    match /orders/{doc} {
      allow read: if true;
      allow create: if request.auth != null;
    }
  }
}
```

## 3. Domenni ruxsat etilganlar ro'yxatiga qo'shing
Google login popup ishlashi uchun, saytni qayerga joylasangiz
(masalan `sizning-domen.uz` yoki Vercel/Firebase Hosting manzili),
o'sha domenni: Firebase Console → **Authentication** → **Settings**
→ **Authorized domains** → **Add domain** orqali qo'shishingiz kerak.
`localhost` odatda avtomatik ro'yxatda bo'ladi, shuning uchun
kompyuteringizda local serverda sinab ko'rish mumkin (fayl:// orqali
ochilsa, popup ishlamasligi mumkin — python -m http.server yoki
shunga o'xshash local server ishlatib oching).

## Eslatma
- Savat (cart) faqat shu qurilmada saqlanadi (localStorage) — bu odatiy holat.
- Mahsulotlar va buyurtmalar Firestore'da saqlanadi — barcha foydalanuvchilarga
  real vaqtda (real-time) ko'rinadi.
- Mahsulot qo'shish yoki buyurtma berish uchun Google orqali kirish talab qilinadi.
