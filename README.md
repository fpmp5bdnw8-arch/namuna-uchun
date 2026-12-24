# Shohjahon & Yasmina — online taklifnoma (yashil akvarel uslub)

Statik sayt: `index.html` + rasmlar + musiqa. Server kerak emas.

## Fayllar
| Fayl | Nima |
|---|---|
| index.html | Butun sayt. Ma'lumotlar `const CONFIG = {...}` ichida |
| parda.jpg, manzara.jpg | Ochilish pardasi va asosiy manzara |
| parda-tepa.png, gullar.png, kapalak.png, qush.png | Shaffof bezaklar |
| music.m4a | Fon musiqasi |
| firestore.rules | Tilaklar bazasi uchun xavfsizlik qoidalari |

## Ma'lumotlarni o'zgartirish
`index.html` → `CONFIG`: ismlar, oila, sana, manzil, xarita havolalari, karta raqami, musiqa.
Shaxsiy havola: `.../?mehmon=Akmal aka`

## GitHubga yuklash va havola olish
```bash
git init
git add .
git commit -m "Taklifnoma"
git branch -M main
git remote add origin https://github.com/USERNAME/shohjahon-yasmina.git
git push -u origin main
```
Keyin GitHub'da: **Settings → Pages → Branch: main / (root) → Save**.
Havola: `https://USERNAME.github.io/shohjahon-yasmina/`

## Tilaklar kitobi (hammaga ko'rinadigan)
GitHub Pages faqat statik sayt, shuning uchun tilaklar bepul Firebase Firestore bazasida saqlanadi.
Sozlamasangiz ham sayt ishlaydi, lekin demo rejimda: tilaklar faqat o'sha qurilmada ko'rinadi.

1. https://console.firebase.google.com → **Add project** (Analytics shart emas).
2. **Build → Firestore Database → Create database** (production mode, region: eur3 yoki yaqini).
3. **Rules** bo'limiga `firestore.rules` faylidagi matnni qo'yib **Publish** qiling.
4. **Project settings → General → Your apps → Web (</>)** → ilova qo'shing. Chiqqan `apiKey` va `projectId` ni oling.
5. `index.html` ichida:
   ```js
   wishes: {
     firebase: { apiKey: "AIza...", projectId: "mening-loyiham" },
     collection: "shohjahon-yasmina"
   }
   ```
6. Yangi taklifnoma uchun `collection` nomini o'zgartiring. Bitta Firebase loyihasi hamma taklifnomalarga yetadi.

Himoya: qoidalar faqat o'qish va yangi tilak qo'shishga ruxsat beradi (tahrirlash/o'chirish yo'q),
ism 40, matn 300 belgigacha. Forma ichida bot tuzog'i va 20 soniyalik kutish bor.
Nomaqbul tilakni o'chirish: Firebase Console → Firestore → hujjatni o'chirish.

Rasm va musiqa har biri ~500 KB dan oshmasa, telefonda tez ochiladi.
