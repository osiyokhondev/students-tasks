# Baxtibay Sobirboyev — Task Management App (JSONPlaceholder)

**Daraja:** O'rta  
**Loyiha:** Task Management App (Todo List)  
**API:** [JSONPlaceholder /todos](https://jsonplaceholder.typicode.com/) — bepul, kalit kerak emas

---

## Loyiha Haqida

JSONPlaceholder API dan real todos ma'lumotlarini oluvchi, tahrirlaya oladigan va boshqara oladigan task management iluvasini yarating. API dan todos olish, localStorage'da o'zgarishlarni saqlash, va real CRUD operatsiyalarini qo'llab-quvvatlang. Frontend va backend data sinxronizatsiyani o'rganasiz.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **API dan todos yuklab olish** — sahifa yuklanganda barcha todos:
  - 10-20 ta todo ko'rsatish
  - Har todo: completed status, title, userID
- [ ] **Yangi todo qo'shish** — forma:
  - Title input
  - Description textarea
  - Priority dropdown (High/Medium/Low)
  - Category select
  - "Add Todo" tugmasi
  - localStorage'da saqlash (API'da post qila olmasa, localStorage'dan foydalang)
- [ ] **Todo kartasini ko'rsatish** — gridda yoki ro'yxatda:
  - Checkbox — completed/uncompleted
  - Sarlavha (tugallansa strikethrough)
  - User ID / Owner
  - Priority badge
  - Edit/Delete tugmalari
- [ ] **Edit funksionaligi** — todo'ni tahrirlash:
  - Forma chiqsa mavjud ma'lumotlar pre-filled
  - localStorage'da yangilash (yoki simulate PUT request)
- [ ] **Delete funksionaligi** — todo o'chirish:
  - localStorage'dan olib tashlash (yoki simulate DELETE request)
  - "Ishonch qilasizmi?" confirmation
- [ ] **Checkbox — tugallash** — completed status:
  - Toggle completed boolean
  - Strikethrough va color o'zgarish
  - localStorage'da yangilash
- [ ] **Filter by user** — dropdown:
  - API'da turli user ID lar mavjud
  - Tanglangan user'ning todos'lari chiqadi
- [ ] **Priority filter** — High/Medium/Low
- [ ] **Qidiruv** — todo nomiga asoslanib real-time filter
- [ ] **Sorting** — tartiblash:
  - Completed/Uncompleted dastlab
  - Priority bo'yicha
  - A-Z bo'yicha
- [ ] **Todo hisoblagichi** — pastda:
  - "Jami: 20"
  - "Tugallangan: 7"
  - "Qoldiq: 13"
- [ ] **Responsive design** — mobil va desktop
- [ ] **localStorage da saqlash** — o'zgarishlar persist bo'lsin
- [ ] **Loader va error handling** — API xatosi bo'lsa xabari

---

## Foydalaniladigan API Manzillari

```
GET https://jsonplaceholder.typicode.com/todos
  → Barcha todos (200 ta)

GET https://jsonplaceholder.typicode.com/todos/{id}
  → Bitta todo

GET https://jsonplaceholder.typicode.com/users/{userId}/todos
  → User uchun todos

POST https://jsonplaceholder.typicode.com/todos
  → Yangi todo (simulate qilish mumkin)

PUT https://jsonplaceholder.typicode.com/todos/{id}
  → Todo yangilash (simulate)

DELETE https://jsonplaceholder.typicode.com/todos/{id}
  → Todo o'chirish (simulate)
```

**Javob formati:**
```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

---

## Figma Dizayn Maslahatları

1. **Header** — Sarlavha, Filter/Sort controls
2. **Input Form** — Yangi todo qo'shish
3. **Todo Grid/List** — Kartalarning asosiy ko'rinishi
4. **Statistics Bar** — Pastda hisoblagichlar

Ranglar: Blue (#2563eb), Green (#10b981), Red (#ef4444)

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| API dan todos yuklab olish | 20 |
| Todos ko'rsatish va grid | 12 |
| Checkbox va completed status | 12 |
| Edit/Delete funksionaligi | 15 |
| Filter va sort | 12 |
| localStorage da saqlash | 10 |
| Responsive design | 10 |
| Error handling va loader | 5 |
| Kod sifati | 4 |
| **Jami** | **100** |
