# Ismoil Tolaganov — E-Learning Platform (Open Trivia DB)

**Daraja:** Advanced  
**Loyiha:** E-Learning Platform  
**API:** [Open Trivia Database](https://opentdb.com/api_config.php) — bepul, kalit kerak emas

---

## Loyiha Haqida

Open Trivia DB API dan interactive learning platform yarating. Kategoriyaga asoslanib quizlar yuklab olish, savollarni ko'rish, javob berishni kuzatish, va progressni chartlar orqali ko'rish. Real API integration, progress tracking, va educational UX'ni o'rganasiz.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **Kategoriyalar ro'yxati** — API dan kategoriyalarn olish:
  - Har kategoriya: nomi, ID
  - Select/Dropdown formatida
  - Har kategoriyani bosish → quiz boshlanadi
- [ ] **Quiz tayyorlash ekrani** — quiz boshlanishidan oldin:
  - Kategoriya tanlangan (API dan)
  - Qiyinchilik darajasi: Easy / Medium / Hard
  - Savollar soni: 5, 10, 15 (slider)
  - "Viktorinani Boshlash" tugmasi
- [ ] **Quiz ekrani** — bitta savol bir vaqtda:
  - Savol matni (HTML decoded)
  - 4 ta javob tugmasi (true/false yoki multiple choice)
  - Javoblar randomized
  - Progress bar / "3 savol 10 dan" hisoblagich
  - Taymeri (15 soniya per question) - vaqt tugasa avtomatik o'tadi
- [ ] **Javob fikr-mulohazasi** — javob beribgandan keyin:
  - Har 1 soniya pauza
  - To'g'ri javob yashil, xato qizil
  - Quyilgan javob va to'g'ri javob ko'rinsin
- [ ] **Natijalari ekrani** — oxirida:
  - Score / Total (masalan "7 / 10")
  - Foiz ("70%")
  - Har savol ro'yxati:
    - Savol matni
    - Foydalanuvchi javabi
    - To'g'ri javob
    - Status (✓ yoki ✗)
  - "Yana O'yna" tugmasi
  - "Boshqa kategoriya" tugmasi
- [ ] **Progress tracking** — localStorage'da saqlash:
  - Kategoriya bo'yicha eng yaxshi score
  - Oxirgi quiz natijasi
  - Jami o'yinlab chiqilgan quizlar
- [ ] **Statistics dashboard** (opsional):
  - Kategoriya bo'yicha yuqori ball'lar
  - Jami tugallangan quizlar
  - O'rta skori
- [ ] **Difficulty level color coding**:
  - Easy = Yashil
  - Medium = Saryo
  - Hard = Qizil
- [ ] **HTML decoding** — API HTML kodirlangan matn qaytaradi:
  - `&amp;` → `&`
  - `&#039;` → `'`
  - `&quot;` → `"`
  - Dekodi qilish MAJBURIY
- [ ] **Responsive design** — mobil quiz friendly
- [ ] **Loader va error handling** — API xatosi bo'lsa xabari

---

## Foydalaniladigan API Manzillari

```
GET https://opentdb.com/api_category.php
  → Barcha kategoriyalar

GET https://opentdb.com/api.php
  ?amount={soni}
  &category={category_id}
  &difficulty={easy|medium|hard}
  &type=multiple
  &encode=url3986
  → Savollar

Misol:
https://opentdb.com/api.php?amount=10&category=9&difficulty=medium&type=multiple
```

**Javob formati:**
```json
{
  "response_code": 0,
  "results": [
    {
      "category": "General Knowledge",
      "type": "multiple",
      "difficulty": "medium",
      "question": "What is the capital of France?",
      "correct_answer": "Paris",
      "incorrect_answers": ["London", "Berlin", "Madrid"]
    }
  ]
}
```

---

## Figma Dizayn Maslahatları

1. **Setup Screen** — Kategoriya, difficulty, quantity selectlari + big "Boshlash" button
2. **Quiz Screen** — Savol (katta), 4 ta javob tugmasi, progress bar, taymeri
3. **Results Screen** — Score, ntijalari ro'yxati, "Yana O'yna" button

Ranglar: Easy=Green (#10b981), Medium=Amber (#f59e0b), Hard=Red (#ef4444)

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| API dan kategoriyalarni olish | 12 |
| Quiz setup ekrani | 10 |
| Savollar API dan fetch qilish | 15 |
| Quiz ekrani (savol, javoblar, progress) | 15 |
| Taymeri funksionaligi | 12 |
| Javob feedback (yashil/qizil) | 10 |
| Natijalari ekrani | 12 |
| HTML decoding | 8 |
| localStorage progress | 8 |
| Responsive design | 5 |
| **Jami** | **100** |
