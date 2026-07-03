# Xojiakbar Muhammadjonov — Blog Platform

**Daraja:** O'rta-Advanced  
**Loyiha:** Blog Platform  
**API:** [JSONPlaceholder](https://jsonplaceholder.typicode.com/) — bepul, kalit kerak emas

---

## Loyiha Haqida

Medium yoki Dev.to kabi blogging platformasi yarating. Foydalanuvchilar postlarni o'qishlari, izohlar qo'shishlari, muallif bo'yicha filterlashi va butun blogging ecosystem'ni o'zlashtira oladilar. Siz multiple API endpoints, data relationships, va complex UI'ni o'rganasiz.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **Blog Home Sahifasi** — postlarning ro'yxati:
  - Featured post (birinchisi kattaroq, jonli rang)
  - Qolgan postlar grid yoki ro'yxatda (10 ta per page)
  - Har post kartasida: Sarlavha, excerpt, muallif, sana, o'qish vaqti, kategoriya
- [ ] **Paginatsiya** — 10 post per page:
  - Oldingi / Keyingi tugmalari
  - Sahifa nomerasi ko'rinishi
- [ ] **Post detalyalari** — kartani bosish → full post:
  - Sarlavha (katta)
  - Muallif informatsiyasi: nomi, email, vebsayti
  - Publikatsiya sanasi
  - O'qish vaqti tahmini (soz soni / 200)
  - Post mataninig to'liq mazmuni
  - Kategoriya/Tags
- [ ] **Commentlar** — post'i pastida:
  - "Commentlar ({count})" headeri
  - Har commentda: Foydalanuvchi nomi, email, comment matni
  - Qasimviy comment form (input + submit) — real post bo'lmasa, hardcoded bo'lishi mumkin
- [ ] **Author filter/sidebar** — o'ng tomonda:
  - Top authors ro'yxati
  - Avtorni bosing → faqat uning postlari chiqadi
  - Post soni har avtor bilan
- [ ] **Qidiruv** — post sarlavhasiga asoslanib:
  - Real-time filter
  - Qidiruv natijalari
- [ ] **Recent posts sidebar** — eng yangi 5 ta post
- [ ] **Categories/Tags** — postni kategoriyalash:
  - Har post bir kategoriyaga tegishli bo'lsin
  - Kategoriya bo'yicha filter
- [ ] **Reading time estimation** — "5 min read" ko'rinishi
- [ ] **Responsive design** — mobil (1 ustun), tablet (2), desktop (3+sidebar)
- [ ] **Loader va error handling**
- [ ] **Breadcrumb navigation** — Home > Author > Post sarlavhasi

---

## Foydalaniladigan API Manzillari

```
GET https://jsonplaceholder.typicode.com/posts
  ?_start=0&_limit=10
  → Sahifali postlar

GET https://jsonplaceholder.typicode.com/posts/{id}
  → Bitta post

GET https://jsonplaceholder.typicode.com/comments?postId={id}
  → Post'i uchun commentlar

GET https://jsonplaceholder.typicode.com/users
  → Barcha mualliflar

GET https://jsonplaceholder.typicode.com/users/{userId}/posts
  → Muallif uchun postlar
```

**Javob formati:**
```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident...",
  "body": "quia et suscipit...",
  "comments": [
    {
      "postId": 1,
      "id": 1,
      "name": "id labore ex et quam laborum",
      "email": "Eliseo@gardner.biz",
      "body": "laudantium enim..."
    }
  ]
}
```

---

## Figma Dizayn Maslahatları

**Uch sayfali:**

1. **Blog Home**
   - Featured post (katta, rasm yoki gradient)
   - Recent posts grid (3 ustun)
   - Sidebar: Authors, Categories, Recent posts

2. **Author Page**
   - Author bio card (avatar, nomi, bio)
   - Shu avtorning barcha postlari

3. **Post Detail**
   - Sarlavha (katta), author info, sana
   - Post body (markdown stili)
   - Comments section
   - "Back to blog" link

**Ranglar:**
- Primary: #1e40af (Blue-800)
- Secondary: #059669 (Emerald)
- Background: #f8fafc
- Cards: White

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| Postlarni fetch qilish va ko'rsatish | 15 |
| Paginatsiya (10 per page) | 10 |
| Post detalyalari va commentlar | 15 |
| Author filter va page | 12 |
| Qidiruv funksionaligi | 10 |
| Reading time estimation | 8 |
| Responsive design | 10 |
| Sidebar components | 10 |
| Error handling va loader | 5 |
| Kod sifati | 5 |
| **Jami** | **100** |
