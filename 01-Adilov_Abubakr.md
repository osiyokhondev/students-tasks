# Adilov Abubakr — E-Commerce Product Page

**Daraja:** Boshlang'ich  
**Loyiha:** E-Commerce Product Page  
**API:** [Fake Store API](https://fakestoreapi.com/) — bepul, kalitni olish shart emas

---

## Loyiha Haqida

Haqiqiy e-tijorat vebsayti kabi mahsulot ro'yxatini ko'rsatuvchi, tavsiylarni, narxlarni va reyting informatsiyasini API dan oluvchi dinamik vebsaytni yarating. Foydalanuvchilar mahsulotlarni qidirishlari, kategoriyalar bo'yicha filterlashi, savatga qo'shishlari va ularni boshqarishlari mumkin bo'ladi. Bu asosiy CRUD operatsiyalari, DOM manipulyatsiyasi va state boshqaruvini o'rganish uchun kuchli amaliyotdir.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **Mahsulot ro'yxati** — API dan barcha mahsulotlarni fetch qiling va 3 ustunli gridda ko'rsating
- [ ] **Mahsulot kartasi** — har bir kartada:
  - Mahsulot rasmi (API dan)
  - Nomi
  - Narxi
  - Reyting (5 yulduzli reyting tizimi)
  - "Savatga Qo'shish" tugmasi
- [ ] **Mahsulot detalyalari** — kartani bosish → modal/boshqa sahifa ochiladi:
  - To'liq tavsif
  - Kategoriya
  - Omborda nechta borligini ko'rsatish
  - Foydalanuvchi sharhlarini ko'rsatish (simulyatsiya)
- [ ] **Savatga qo'shish** — tugmani bosish savatga qo'shadi:
  - Savat raqami header'da odilari belgi sifatida ko'rinadi
  - Bir xil mahsulot 2 marta qo'shirilsa miqdor oshadi
- [ ] **Savatni boshqarish** — savat ichasida:
  - Har bir item: rasm, nom, miqdor (+/-), narx
  - "O'chirish" tugmasi har bir item uchun
  - Umumiy narx avtomatik hisoblanadi
  - Savatni tozalash tugmasi
- [ ] **Qidiruv** — mahsulot nomiga asoslanib real-time filter
- [ ] **Kategoriya filterleri** — "Hammasini ko'rsatish", Electronics, Jewelery, Men's clothing, Women's clothing
- [ ] **Sorting** — Narx (past-yuqori), Reyting (yuqori-past), Nomi (A-Z)
- [ ] **localStorage** — savat ma'lumotlarini saqlash, sahifa yangilansa ham ma'lumotlar qoladi
- [ ] **Responsive design** — mobil (1 ustun), planshet (2 ustun), desktop (3 ustun)
- [ ] **Yuklanish indikatori** — API chaqirilayotganda loader/spinner ko'rinadi
- [ ] **Xato boshqaruvi** — API xatosi bo'lsa user-friendly xabari chiqadi
- [ ] **Tailwind CSS** — inline style ishlatmang, barcha stil faqat Tailwind class'lar orqali

---

## Foydalaniladigan API Manzillari

```
GET https://fakestoreapi.com/products
  → Barcha mahsulotlar

GET https://fakestoreapi.com/products/{id}
  → Bitta mahsulot (1-20)

GET https://fakestoreapi.com/products/categories
  → Barcha kategoriyalar ro'yxati

GET https://fakestoreapi.com/products/category/{category}
  → Kategoriya bo'yicha mahsulotlar
  → Masalan: /category/electronics
```

**Javob formati:**
```json
{
  "id": 1,
  "title": "Fjallraven Backpack",
  "price": 109.95,
  "description": "Your perfect pack for...",
  "category": "electronics",
  "image": "https://...",
  "rating": {
    "rate": 3.9,
    "count": 120
  }
}
```

---

## Figma Dizayn Maslahatları

**3 ta asosiy ekran:**

1. **Mahsulot Ro'yxati Sahifasi**
   - Header: Logo, Search bar, Cart icon (counter)
   - Sidebar: Category filter radio buttons
   - Main area: 3-ustunli grid mahsulot kartalarining
   - Footer: Links, social media

2. **Mahsulot Detalyalari**
   - Katta rasm chap tomonda
   - O'ng tomonda: Nom, narx (katta), reyting, "Savatga Qo'shish" tugmasi
   - To'liq tavsif pastda

3. **Savat Sahifasi**
   - Item ro'yxati table formatida
   - Har satrdagi: Rasm, Nom, Miqdor changer, Narx, O'chirish tugmasi
   - Ostida: Umumiy narx, "Checkout" tugmasi

**Ranglar:**
- Primary: #2563eb (Blue-600)
- Success: #10b981 (Green)
- Danger: #ef4444 (Red)
- Background: #f9fafb
- Cards: White

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| API dan mahsulotlarni fetch qilish va ko'rsatish | 20 |
| Qidiruv va kategoriya filterlari | 15 |
| Savatga qo'shish/o'chirish funksionalligi | 20 |
| Savatni localStorage da saqlash | 10 |
| Responsive design (mobile/tablet/desktop) | 15 |
| Yuklanish va xato boshqaruvi | 10 |
| Kod sifati (naming, structure) | 10 |
| **Jami** | **100** |
