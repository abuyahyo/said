# «Kun so‘zi» rasmlari

Bot dushanba, chorshanba va juma kunlari ertalab @saidacademy kanaliga `worker/words.js` ro‘yxatidagi
navbatdagi so‘zni 1080×1080 rasm sifatida yuboradi. Rasmlar `kun/` papkasida, saytning o‘zidan beriladi
(`https://saidacademy.uz/kun/v3-<xesh>.jpg`). Dizayn o‘zgarsa, `CARD_VERSION` ni `render.mjs` va
`worker/worker.js` da birga oshiring.

- `template.html` — kartochka dizayni (ranglar, shriftlar, joylashuv).
- `render.mjs` — `words.js` dagi har bir so‘z uchun rasm yaratadi.
- Tarjima va misol tarjimasi yangi o‘zbek lotin alifbosida yoziladi: o‘ → ō, g‘ → ḡ, sh → ş, ch → ç
  (tutuq belgisi ’ o‘zgarmaydi). Yangi so‘z qo‘shganda ham shu harflardan foydalaning.
- `assets/fonts/poppins-*.ttf` — Poppins’da ḡ/Ḡ harfi yo‘q edi, u shriftga qo‘shilgan: «g»/«G» ustiga
  Poppins’ning o‘z macron belgisi (ō dagi bilan bir xil), OFL litsenziyasi o‘zgartirishga ruxsat beradi.
- `assets/fonts/amiri-nomarks.woff2` — Amiri’ning harakatlari bo‘sh nusxasi. Kartochkada harflar to‘q,
  harakatlar och rangda chiqishi uchun so‘z ikki qatlamda chiziladi: pastda oddiy Amiri (och rang),
  ustida shu nusxa (to‘q rang). Ikkala qatlam bir xil shakllanadi, shuning uchun harflar aniq ustma-ust tushadi.

Fayl nomi so‘z qatorining SHA-256 xeshidan olinadi, worker ham shunday hisoblaydi. So‘z yoki
misol o‘zgartirilsa, rasmni qayta yaratish kerak; aks holda bot shu kuni matnli post yuboradi.

```
npm i -D playwright      # bir marta
node tools/word-cards/render.mjs            # faqat yangi/o‘zgargan so‘zlar
node tools/word-cards/render.mjs --force    # hammasini qaytadan
node tools/word-cards/render.mjs --only 12  # bitta so‘z (0 dan sanaladi)
```

Ro‘yxatdan olib tashlangan so‘zlarning eski rasmlari avtomatik o‘chiriladi.
