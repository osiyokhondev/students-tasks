# Rixsiyev Akmal — Movie Database Browser

**Daraja:** O'rta-Advanced  
**Loyiha:** Movie Database Browser (TMDB API)  
**API:** [TMDB API](https://www.themoviedb.org/settings/api) — bepul API key

---

## Loyiha Haqida

Millionlab kinolarni qidiruv qila oladigan, sevimlilarga qo'sha oladigan va kinoning to'liq detalyalarini ko'ra oladigan kino katalogi yarating. Paginatsiya, filtering, favorites management, va localStorage integration qo'llab-quvvatlang. Siz professional API integration, state management, va kompleks UI logic'ni o'rganasiz.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **Popular kinolari ko'rsatish** — sahifa yuklanganda dastlab popular kinolar chiqadi:
  - 5x5 grid (desktop'da)
  - Har karta: Poster rasm, film nomi, yili, reyting, favorite tugmasi
  - Paginatsiya: Oldingi/Keyingi tugmalari
- [ ] **Qidiruv** — film nomiga asoslanib qidiruv:
  - Search bar'ga matni yozilsa real-time filter
  - Enter bosilsa API dan yangi natijalar
  - Paginatsiya yana aktiv bo'ladi
- [ ] **Film detalyalari** — kartani bosish → modal/detail page:
  - Katta poster rasm
  - Film nomi, yili, rating (0-10 dan ⭐⭐⭐ ko'rsatish)
  - To'liq tavsif (overview)
  - Budget va revenue (agar mavjud)
  - Genre'lar
  - Runtime (davomiyligi)
  - Cast (birinchi 5 aktyor)
  - Production companies
- [ ] **Favorite'lar** — heart ikonka:
  - Bosing → qizil ❤️
  - Yana bosing → oq 🤍
  - "Mening Sevimlilarim" tab'i → saqlangan kinolar ko'rinadi
  - localStorage'da saqlansin
- [ ] **Rating displayer** — yulduzlar:
  - 8.5 rating → ⭐⭐⭐⭐⭐ (4-5 yulduz)
  - 6.0 rating → ⭐⭐⭐ (3 yulduz)
  - Reng o'zgarganini qo'llab-quvvatlang (sariq)
- [ ] **Genre filter** — sidebar'da checkbox'lar:
  - Action, Comedy, Drama, Horror, Sci-Fi, etc.
  - Multi-select imkoniyati
  - Tanlangan genre'lar bo'yicha filter qiling
- [ ] **Sort options** — dropdown:
  - Popularity (ortiqcha popular dastlab)
  - Rating (yuqori dastlab)
  - Release date (yangi dastlab)
- [ ] **"Now Playing" tab** — hozir tayyorlida bo'lgan kinolar
- [ ] **"Upcoming" tab** — tez orada chiqqadigan kinolar
- [ ] **Paginatsiya** — Next/Previous tugmalari:
  - Joriy sahifa nomerasi ko'rinadi (masalan "2 / 50")
  - Sahifa sonini kiritish imkoniyati (opsional)
- [ ] **Responsive design** — mobil (2 ustun), tablet (3), desktop (5)
- [ ] **Loader va error handling** — API xatosi bo'lsa xabari
- [ ] **Recent searches** — oxirgi 5 ta izlanish qo'llab-quvvatlang (opsional)
- [ ] **Dark theme** — sinema atmosferas uchun

---

## Foydalaniladigan API Manzillari

```
GET https://api.themoviedb.org/3/movie/popular
  ?api_key={API_KEY}
  &page={page}
  → Popular kinolar

GET https://api.themoviedb.org/3/search/movie
  ?api_key={API_KEY}
  &query={search_term}
  &page={page}
  → Qidiruv

GET https://api.themoviedb.org/3/movie/{movie_id}
  ?api_key={API_KEY}
  &append_to_response=credits,videos
  → Bitta filmning detalyalari (cast va videolar bilan)

GET https://api.themoviedb.org/3/movie/now_playing
  ?api_key={API_KEY}
  → Hozir tayyorida

GET https://api.themoviedb.org/3/movie/upcoming
  ?api_key={API_KEY}
  → Tez orada chiqqadigan
```

**Poster URL:**
```
https://image.tmdb.org/t/p/w500{poster_path}
```

**Javob formati:**
```json
{
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "poster_path": "/pB8BM7pdSp6B6Ih7QZ4DrQ3PmJK.jpg",
      "release_date": "1999-10-15",
      "vote_average": 8.4,
      "overview": "An insomniac...",
      "genre_ids": [18, 28]
    }
  ],
  "total_pages": 500
}
```

---

## Figma Dizayn Maslahatları

**Dark Cinema Theme:**

1. **Header**
   - Logo (kino relyef)
   - Search bar (o'ng tomonda)
   - Tabs: Popular / Now Playing / Upcoming / My Favorites

2. **Sidebar** (masalabot)
   - Genre filter checkbox'lari
   - Sort dropdown

3. **Main Grid**
   - Poster'lar 5-ustunli grid
   - Hover'da rating va favorite tugmasi ko'rinadi
   - Click → detail modal

4. **Detail Modal**
   - Chap: Katta poster
   - O'ng: Nomi, yili, reyting, overview, cast, release status

**Ranglar:**
- Background: #0f172a (Dark slate)
- Cards: #334155 (Slate-700)
- Primary: #ec4899 (Pink)
- Accent: #06b6d4 (Cyan)
- Text: #f1f5f9 (Light)

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| Popular/Search kinolari fetch qilish | 15 |
| Paginatsiya (Next/Previous) | 10 |
| Film detalyalari modal | 15 |
| Favorite'lar qo'shish/o'chirish | 12 |
| localStorage da saqlash | 10 |
| Genre va sort filterlari | 12 |
| Rating ko'rsatish (yulduzlar) | 8 |
| Responsive design | 10 |
| Loader va error handling | 5 |
| Kod sifati | 3 |
| **Jami** | **100** |
