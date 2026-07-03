# Abdulaziz Sogatmuminov — Music Streaming Platform

**Daraja:** Advanced  
**Loyiha:** Music Streaming Platform  
**API:** [iTunes API](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/) + [Lyrics.ovh](https://lyricsovh.appspot.com/)

---

## Loyiha Haqida

Spotify kabi muzika streaming platformasi yarating. Foydalanuvchilar qo'shiqlarni qidirushi, audio player'da ijro etishi, pleylist yaratishi, va sevimlilarga qo'shishlari mumkin bo'ladi. Audio API, playlist management, va localStorage state'ni o'rganasiz.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **Qidiruv paneli** — ITunes'dan qo'shiq qidiruv:
  - Search input
  - "Search" tugmasi yoki Enter
  - Qidiruv natijalari grid'da
- [ ] **Qo'shiq kartalarini ko'rsatish** — 5 ustunli grid:
  - Albom arti (rasm)
  - Qo'shiq nomi
  - Artist nomi
  - Duration
  - "Play" tugmasi
  - "Like" ❤️ ikonka
  - Price/Preview button
- [ ] **Audio player** — bottom'da fixed bar:
  - Qo'shiq cover (kichkina)
  - Qo'shiq nomi + artist (o'rta)
  - Play/Pause tugmasi (katta)
  - Next/Previous buttons
  - Progress bar (scrubbing imkoniyati)
  - Current time / Total duration
  - Volume control
  - Shuffle va Repeat mode
- [ ] **30-soniyalik preview** — Play bosilsa:
  - <audio> tegi orqali ijro
  - Preview URL iTunes'dan olish
  - Loop bo'lmasa 30s'dan keyin to'xtadi
- [ ] **Qo'shiq so'zlari** — "Lyrics" tugmasi bosilsa:
  - Lyrics.ovh API dan olish
  - Modal'da ko'rsatish
  - Artist va song nomi xush-xushak
- [ ] **Pleylist yaratish** — "Pleylist qo'shish" tugmasi:
  - Pleylist nomi input
  - Create button
  - Pleylist ko'rinadi sidebar'da
- [ ] **Pleylist'ga qo'shiq qo'shish** — har qo'shiq kartada:
  - "+" tugmasi yoki drag-drop
  - Qaysi pleylist'ga qo'shish dropdown
- [ ] **Pleylist'ni ko'rish** — pleylist'ni bosing:
  - Pleylist nomi
  - Qo'shiqlar ro'yxati (table formatida)
  - Har qo'shiq uchun remove option
  - Pleylist delete option
- [ ] **Like/Favorite** — ❤️ ikonka:
  - localStorage'da saqlash
  - "Mening Sevimlilari" pleylist avtomati
- [ ] **Recently Played** — oxirgi 20 ta qo'shiq:
  - Sidebar'da recent tracks
  - Click → player'da ijro
- [ ] **Queue management** — keyingi qo'shiqlar:
  - Queue panel (right sidebar)
  - Reorder imkoniyati
  - Remove from queue
- [ ] **Shuffle va Repeat modes** — toggle button'lar:
  - Shuffle: off / on
  - Repeat: off / one / all
- [ ] **Browse/Genres** (opsional) — genre'lar bo'yicha browse
- [ ] **localStorage integration**:
  - Pleylist'lar
  - Favorites
  - Recent plays
  - Queue
- [ ] **Responsive design** — mobile player
- [ ] **Dark theme** — Spotify-like dark interface

---

## Foydalaniladigan API Manzillari

```
GET https://itunes.apple.com/search
  ?term={search_query}
  &media=music
  &limit=20
  → Qo'shiq qidiruv

Javob strukturi:
{
  "results": [
    {
      "trackName": "Shape of You",
      "artistName": "Ed Sheeran",
      "collectionName": "÷ (Deluxe)",
      "artworkUrl100": "url",
      "trackViewUrl": "url",
      "previewUrl": "preview_url",
      "trackTimeMillis": 237000,
      "trackPrice": 1.29
    }
  ]
}

GET https://api.lyrics.ovh/v1/{artist}/{song}
  → Qo'shiq so'zlari

Javob:
{
  "lyrics": "So shape of you...",
  "error": false
}
```

---

## Figma Dizayn Maslahatları

1. **Main Grid** — Qo'shiq kartalarining grid
2. **Player Bar** — Bottom fixed bar + controls
3. **Sidebar** — Pleylist'lar, Recent, Queue

Ranglar: #1db954 (Spotify green), #191414 (Dark), #1ed760 (Bright green)

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| iTunes API dan qidiruv | 15 |
| Audio player controls | 20 |
| Preview ijro (30 sek) | 10 |
| Pleylist CRUD | 15 |
| Favorites/Like | 10 |
| Lyrics integration | 10 |
| Queue management | 10 |
| localStorage integration | 5 |
| Responsive design | 5 |
| **Jami** | **100** |
