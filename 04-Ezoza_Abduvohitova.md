# Ezoza Abduvohitova — Restaurant Menu Catalog

**Daraja:** O'rta  
**Loyiha:** Restaurant Menu Digital Catalog  
**API:** [TheMealDB](https://www.themealdb.com/api.php) — bepul, kalit kerak emas

---

## Loyiha Haqida

Restoran menyusini ko'rsatuvchi to'liq taom katalogi yarating. Foydalanuvchilar taom qidirishi, kategoriyalar bo'yicha filterlashi, miqdor tanlamashlari, savatga qo'shishlari va sotib olishlari mumkin bo'ladi. Buning uchun siz advanced API filtering, dynamic shopping cart logic, va localStorage state management'ni o'rganasiz. Haqiqiy e-commerce'ning vazifalarini simulyatsiya qilish — juda muhim!

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **Taom kartalarini ko'rsatish** — 3-4 ustunli grid:
  - Taom rasmi
  - Nomi
  - Kategoriya tag
  - Narxi (simulyatsiya: $5-20)
  - Reyting yulduzlar
  - "Savatga Qo'shish" tugmasi
- [ ] **Kategoriya tab'lari** — Soosi, Non, Mish ovqatlari, Shirinliklar, Ichimliklar:
  - Tab'ni bosing → faqat shu kategoriyaning taomlar ko'rinadi
  - Masalan: "Sousi" tab'i bosild → faqat chicken, beef, pasta, seafood va veg qisqalar ko'rinadi
- [ ] **Qidiruv** — taom nomiga asoslanib real-time filter
  - "Chicken" yozilsa faqat chicken qisqalari chiqadi
- [ ] **Taom detalyalari modal/page** — taom kartasini bosish:
  - Katta rasm
  - To'liq nom
  - Kategoriya
  - Taom tavsifi (API dan yoki simulyatsiya)
  - Ingredientlar ro'yxati (agar API qo'llab-quvvatlarsa)
  - Rasm
  - "Savatga Qo'shish" tugmasi
  - "Yopish" yoki "Orqaga" tugmasi
- [ ] **Savatga qo'shish** — tugmani bosish:
  - Miqdor selectorini chiqarish (default: 1)
  - +/- tugmalari
  - "Savatga Qo'shish" confirm tugmasi
- [ ] **Savat ikonkasi** — header'da:
  - Nechta mahsulot bor ko'rinadi (odilari belgi)
  - Bosish → savat sidbar/modal ko'rinadi
- [ ] **Savat paneli** — o'ng tomonda yoki pastda:
  - Har item: Rasm, Nom, Miqdor (+/-), Narx, O'chirish tugmasi
  - Umumiy narx avtomatik hisoblanadi
  - "Checkout" yoki "Buyurtma" tugmasi
  - Agar savat bo'sh bo'lsa "Savat bo'sh" xabari
- [ ] **Qiymat filterlash** — min/max narx slayderi (opsional)
- [ ] **Vegetarian filter** (opsional) — agar taom vegetarian bo'lsa flag qo'shish
- [ ] **Reyting ko'rsatish** — har taomda ⭐⭐⭐⭐⭐ (simulyatsiya)
- [ ] **localStorage da savat saqlash** — sahifa yangilansa ham savat qoladi
- [ ] **Responsive design** — mobil (1 ustun), planshet (2), desktop (3-4)
- [ ] **Loader va error handling** — API xatosi bo'lsa "Taomlar yuklanmadi" xabari

---

## Foydalaniladigan API Manzillari

```
GET https://www.themealdb.com/api/json/v1/1/list.php?c=list
  → Barcha kategoriyalar

GET https://www.themealdb.com/api/json/v1/1/filter.php?c={kategoriya}
  → Kategoriya bo'yicha taomlar
  → Masalan: /filter.php?c=Seafood

GET https://www.themealdb.com/api/json/v1/1/search.php?s={nomi}
  → Taom nomiga asoslanib qidiruv
  → Masalan: /search.php?s=chicken

GET https://www.themealdb.com/api/json/v1/1/lookup.php?i={id}
  → Bitta taomning detalyalari
```

**Javob formati:**
```json
{
  "meals": [
    {
      "idMeal": "52772",
      "strMeal": "Chicken Biryani",
      "strMealThumb": "https://...",
      "strCategory": "Seafood",
      "strIngredients": ["Chicken", "Rice", "Spices"],
      "strInstructions": "Mix and cook..."
    }
  ]
}
```

---

## Figma Dizayn Maslahatları

**Ikkita sahifa:**

1. **Katalog Sahifasi**
   - Header: Logo, Search bar, Cart icon
   - Sidebar: Kategoriya tab'lari, Price filter slider
   - Main: 3-4 ustunli grid taom kartalarining
   - Har karta: Rasm, nom, kategoriya, narx, reyting, qo'shish tugmasi

2. **Savat Sidbar/Modal**
   - Item ro'yxati
   - Har itemda: Rasm (kichkina), Nom, Miqdor changer, Narx, Delete tugmasi
   - Pastda: Umumiy narx (katta), "Checkout" tugmasi

**Ranglar:**
- Primary: #d97706 (Amber)
- Secondary: #059669 (Emerald)
- Buttons: #7c3aed (Violet)
- Background: #f9fafb

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| API dan taomlarni fetch qilish va ko'rsatish | 20 |
| Kategoriya tab'lari va filterlash | 15 |
| Qidiruv funksionaligi | 10 |
| Savatga qo'shish/o'chirish | 15 |
| Savatni localStorage da saqlash | 10 |
| Taom detalyalari modal | 10 |
| Responsive design | 10 |
| Kod sifati va error handling | 10 |
| **Jami** | **100** |
