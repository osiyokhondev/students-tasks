# Begzod Abdullayev — Weather Dashboard

**Daraja:** Boshlang'ich-O'rta  
**Loyiha:** Weather Dashboard  
**API:** [OpenWeatherMap](https://openweathermap.org/api) — bepul API key

---

## Loyiha Haqida

Haqiqiy vaqtda ob-havo ma'lumotlarini ko'rsatuvchi interaktiv ob-havo dasturini yarating. Foydalanuvchilar shahar nomini kiritishlari, Enter bosilsa API dan haqiqiy ob-havo ma'lumotlarini olishlari va dinamik interfeys orqali ko'rishlari kerak. Ob-havo shartiga asoslanib background rangini o'zgartiring (sunny=sariq, rainy=ko'k, cloudy=kulrang). Async/await, error handling va dynamic UI updates'ni amaliyot qiling.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **Qidiruv paneli** — shahar nomini kiritish, Enter bosilsa fetch qiladi
- [ ] **Haqiqiy vaqtda ob-havo** — API dan ushbu ma'lumotlarni chiqaring:
  - Joriy temperatura (katta shrift)
  - Shahar nomi va davlat kodi
  - Ob-havo tavsifi (Sunny, Cloudy, Rainy, Snowy)
  - Ob-havo ikonkasi
- [ ] **Qo'shimcha ma'lumotlar** — 4 ta kartada:
  - Nisbiy namlik (%)
  - Shamol tezligi (m/s)
  - Atmosfera bosimi (hPa)
  - "Tuyuladi olatqandek" temperatura
- [ ] **3 kunlik prognoz** — pastda 3 karta:
  - Min/Max temperatura
  - Ob-havo ikonka
  - Sana
- [ ] **Dinamic background** — ob-havo statusiga asoslanib:
  - Sunny → Linear gradient sariq-oranjeviy
  - Cloudy → Kulrang gradient
  - Rainy → Ko'k gradient
  - Night → Qora gradient
- [ ] **Sunrise/Sunset** — vaqtlarini ko'rsatish (opsional)
- [ ] **Shahar topilmasa** — "Shaharni topib bo'lmadi. Tekshiring va yana urinib ko'ring" xabari
- [ ] **Yuklanayotganda** — "Yuklanmoqda..." spinner/matni
- [ ] **Network xatosi** — "Internet xatosi. Ulashni tekshiring"
- [ ] **Recent searches** — oxirgi 5 ta izlanish localStorage'da saqlansa (opsional)
- [ ] **Responsive design** — mobil va desktop'da to'g'ri
- [ ] **async/await + try/catch** — majburiy error handling
- [ ] **API key** — .env faylida saqlansin yoki hardcoded bo'lsa ohayligini bilsin

---

## Foydalaniladigan API Manzillari

```
GET https://api.openweathermap.org/data/2.5/weather
  ?q={shahar}
  &units=metric
  &appid={YOUR_API_KEY}
```

**Parametrlar:**
- `q`: Shahar nomi (masalan "London")
- `units`: "metric" (Celsius) yoki "imperial" (Fahrenheit)
- `appid`: Siz olgan API key

**Javob formati:**
```json
{
  "name": "London",
  "sys": {
    "country": "GB",
    "sunrise": 1643856600,
    "sunset": 1643890800
  },
  "coord": {
    "lon": -0.1257,
    "lat": 51.5085
  },
  "main": {
    "temp": 15.2,
    "feels_like": 14.8,
    "humidity": 72,
    "pressure": 1013
  },
  "weather": [
    {
      "main": "Clouds",
      "description": "overcast clouds",
      "icon": "04d"
    }
  ],
  "wind": {
    "speed": 4.5,
    "deg": 230
  }
}
```

---

## Figma Dizayn Maslahatları

**Bitta sahifa:**

1. **Header** — Logo yoki sarlavha
2. **Search Section** — shahar inputi, katta search tugmasi
3. **Main Display** — center'da:
   - Katta temperatura (72px, bold)
   - Shahar nomi (48px, semibold)
   - Ob-havo ikonka (64x64)
   - Tavsifi (16px)
4. **Metrics Cards** — 4 ta kartada asosiy ma'lumotlar (2x2 grid yoki 1x4 mobil'da)
5. **Forecast** — 3 kunlik prognoz kartalarida
6. **Background** — gradient, ob-havo statusiga asoslanib

**Ranglar:**
- Sunny: #fbbf24 → #f59e0b
- Cloudy: #9ca3af → #6b7280
- Rainy: #3b82f6 → #1e40af
- Night: #1f2937 → #111827

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| API dan ma'lumotlarni fetch qilish va ko'rsatish | 20 |
| Haqiqiy vaqtdagi ob-havo (temp, humidity, wind) | 15 |
| 3 kunlik prognoz | 10 |
| Dynamic background (ob-havo-ga asoslanib) | 10 |
| Error handling va loading states | 15 |
| Responsive design | 10 |
| async/await + try/catch | 10 |
| Kod sifati va accessibility | 10 |
| **Jami** | **100** |
