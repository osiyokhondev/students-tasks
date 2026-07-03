# Osiyoxon Sultonbekova — Fitness Tracking App (Exercise API)

**Daraja:** Advanced  
**Loyiha:** Fitness Tracking App  
**API:** [RapidAPI Exercise Database](https://rapidapi.com/p/exercise-database-api) — bepul tier mavjud

---

## Loyiha Haqida

Comprehensive fitness tracking app yarating. API dan mashqlarni olish, workout plan'larni yaratish, progress kuzatish, va statistikalarni charts orqali ko'rish. Real exercise database, complex state management, va progress visualization'ni qo'llab-quvvatlang.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **Exercise database** — API dan barcha mashqlarni olish:
  - Exercise nomi
  - Target muscle group
  - Equipment kerak bo'lsa
  - Exercise type (cardio, strength, etc)
- [ ] **Workout yaratish** — form:
  - Sana picker
  - Exercise sélection dropdown (API dan)
  - Sets, Reps, Weight (agar applicable)
  - Duration (minutlar)
  - Intensity level
  - "Create Workout" tugmasi
- [ ] **Workout log ko'rsatish** — calendar yoki list view:
  - Sana
  - Exercises (har biri uchun sets x reps x weight)
  - Duration
  - Calories estimate
  - Edit/Delete option
- [ ] **Exercise details** — search/select bo'lganda:
  - Exercise nomi
  - Target muscle groups
  - Equipment
  - Instructions/Description
  - Difficulty
- [ ] **Personal Records (PR)** — har exercise uchun:
  - Max weight lifted
  - Date of PR
  - PR badge ko'rinsin
- [ ] **Progress chart** — exercise bo'yicha:
  - Strength progress (30 kunlik trend)
  - Line chart — max weight over time
  - Chart.js bilan render
- [ ] **Muscle group tracking** — chart:
  - Qaysi muscle group'lari eng ko'p trained
  - Pie chart yoki bar chart
- [ ] **Workout statistics** — dashboard:
  - Jami workouts
  - Jami exercises completed
  - Total volume (weight × reps × sets sum)
  - Average workout duration
  - Current streak
- [ ] **Volume calculation** — har workout uchun:
  - Total volume = Sum(weight × reps × sets)
  - Ko'rsatish har workout'da
- [ ] **Streak counter** — ketma-ketli kunlar:
  - Workout history dan calculate
  - Display with trophy icon
- [ ] **Goals tracking** (opsional):
  - Goal qo'shish (masalan "Bench 300 lbs")
  - Progress towards goal
  - Target date
- [ ] **Filter va sort**:
  - Body part filter
  - Sort by date / exercise type
  - Search exercises
- [ ] **Calories estimate** — (heuristic based on exercise):
  - Exercise type, duration, intensity'ga asoslanib
  - Formula: (MET × weight × duration) = calories
- [ ] **localStorage integration**:
  - Workouts history
  - User preferences
  - Progress data
- [ ] **API rate limit handling** — optimal API calls
- [ ] **Responsive design** — mobile friendly
- [ ] **Dark theme** — gym vibes

---

## Foydalaniladigan API Manzillari

```
RapidAPI Exercise Database:
https://exercisedb.p.rapidapi.com/exercises

Query Parameters:
- limit: number (default 10, max 1000)

Headers:
- X-RapidAPI-Key: YOUR_API_KEY
- X-RapidAPI-Host: exercisedb.p.rapidapi.com

Endpoints:

1. Get all exercises:
   GET https://exercisedb.p.rapidapi.com/exercises?limit=1000

2. Get exercises by target muscle:
   GET https://exercisedb.p.rapidapi.com/exercises?target=chest&limit=100

3. Get exercises by equipment:
   GET https://exercisedb.p.rapidapi.com/exercises?equipment=dumbbell

4. Get specific exercise:
   GET https://exercisedb.p.rapidapi.com/exercises/{id}
```

**Exercise Response:**
```json
{
  "id": "0001",
  "name": "3/4 sit-up",
  "target": "abs",
  "bodyPart": "waist",
  "equipment": "body weight",
  "gifUrl": "https://...",
  "instructions": [
    "Lie on your back...",
    "Raise your torso..."
  ]
}
```

---

## API Key Olish (RapidAPI):

1. [RapidAPI](https://rapidapi.com) ga o'ting
2. "Exercise Database" qidiring
3. Free tier'ni tanlang
4. Subscribe qiling
5. API Key'ni oling

---

## Figma Dizayn Maslahatları

1. **Workout Log Page** — Calendar + form + list
2. **Dashboard** — Metrics cards + charts
3. **Stats View** — PR'lar, volume, muscle groups

Ranglar: Red (#f87171), Green (#34d399), Dark (#0f172a)

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| API dan exercises fetch qilish | 15 |
| Exercise selection va filtering | 12 |
| Workout logging (sets, reps, weight) | 15 |
| PR tracking va detection | 12 |
| Progress charts (Chart.js) | 15 |
| Volume calculations | 10 |
| Streak counter | 8 |
| Muscle group statistics | 10 |
| localStorage integration | 5 |
| Responsive design | 5 |
| **Jami** | **100** |
