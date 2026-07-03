# Muhammadayub Komoliddinov — Real Estate Marketplace (Zillow API)

**Daraja:** Advanced  
**Loyiha:** Real Estate Marketplace  
**API:** [Zillow API (RapidAPI)](https://rapidapi.com/p/zillow-api-1) — bepul tier mavjud

---

## Loyiha Haqida

Real estate marketplace API dan haqiqiy moylik ma'lumotlarini oluvchi, filterlashi, sevimlilarga qo'shish va detalyalarini ko'ra oladigan professional platform yarating. Real API integration, advanced filtering, favorites management, va responsive image galleries'ni qo'llab-quvvatlang.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **Moylik ro'yxati** — API dan 20-30 moylik:
  - 3 ustunli grid
  - Har moylikda: Rasm, narx, location, beds, baths, sqft
  - "Detalyalarni Ko'rish" tugmasi
- [ ] **API dan moylik ma'lumotlarini fetch qilish** — tayyorlanish ekranida:
  - Location input → API'ga so'rov yuborish
  - Natijalarni grid'da ko'rsatish
  - Loader ko'rsatish
- [ ] **Filter sidebar** — chap tomonda:
  - Min/Max narx slayderi
  - Location input va auto-complete
  - Bedrooms filter (0-5+)
  - Bathrooms filter (0-3+)
  - Property type (House, Apartment, Condo, Townhome)
  - "Apply Filters" tugmasi
- [ ] **Moylik detalyalari** — modal/page:
  - Katta rasm carousel (next/prev)
  - Narx (besar), location (harita ichida)
  - Specs: Beds, Baths, Sqft, Lot size, Year built
  - Tavsif (MLS description)
  - Agentni ma'lumotlari (agar API qo'llab-quvvatlarsa)
  - "Aloqa Qilish" tugmasi
- [ ] **Favorite'lar** — ❤️ ikonka:
  - localStorage'da saqlash
  - "Mening Sevimlilari" tab'i
- [ ] **Search** — location nomiga asoslanib:
  - API'ga search so'rovi yuborish
  - Natijalari ko'rsatish
- [ ] **Sorting** — dropdown:
  - Price (low-high)
  - Price (high-low)
  - Newest listings
  - Most viewed
- [ ] **Qiymat rangida highlight** — price level:
  - Budget (<$300k) = Yashil badge
  - Mid-range ($300k-$600k) = Saryo badge
  - Premium (>$600k) = Qizil badge
- [ ] **Listing status** — (agar API qo'llab-quvvatlarsa):
  - For Sale / For Rent / Recently Sold
  - Status badge ko'rinsin
- [ ] **Image carousel** — rasm aylantirib ko'rish:
  - Previous/Next tugmalari
  - Image counter (3/8)
  - Thumbnail's pastda
- [ ] **Map view** (opsional) — Leaflet.js:
  - Moyliklar map'da ko'rinsin
  - Narx marker's
- [ ] **Responsive grid** — mobil (1), tablet (2), desktop (3)
- [ ] **Loader va error handling** — API xatosi bo'lsa xabari
- [ ] **API rate limit handling** — API chaqiruvini optimal qilish

---

## Foydalaniladigan API Manzillari

```
RapidAPI Zillow Endpoint:
https://zillow-api.p.rapidapi.com/propertyV2/search

Query Parameters:
- location: string (Address, City, or Zip)
- page: number
- sort: string (relevance, price, newest, etc)

Headers (RapidAPI):
- X-RapidAPI-Key: YOUR_API_KEY
- X-RapidAPI-Host: zillow-api.p.rapidapi.com

Misol:
GET https://zillow-api.p.rapidapi.com/propertyV2/search
  ?location=New York, NY
  &page=1
  &sort=price
```

**Javob formati:**
```json
{
  "properties": [
    {
      "zpid": "12345",
      "address": "123 Main St, New York, NY",
      "price": 450000,
      "beds": 3,
      "baths": 2,
      "sqft": 1800,
      "longitude": -74.0060,
      "latitude": 40.7128,
      "image": "https://...",
      "images": ["url1", "url2", "url3"],
      "description": "Beautiful apartment...",
      "daysOnZillow": 15,
      "type": "apartment"
    }
  ],
  "pagination": {
    "page": 1,
    "totalPages": 25
  }
}
```

---

## API Key Olish (RapidAPI):

1. [RapidAPI](https://rapidapi.com) ga o'ting
2. "Zillow" API qidiring
3. Free tier'ni tanlang (500 req/month)
4. Subscribe qiling
5. API Key'ni oling
6. Headers'da X-RapidAPI-Key qo'shing

---

## Figma Dizayn Maslahatları

1. **Listings Page** — Grid + Filter sidebar
2. **Detail Modal** — Image carousel (70%) + Info (30%)
3. **Map View** (bonus) — Full screen map + Sidebar list

Ranglar: Blue (#1e40af), Green (#10b981), Red featured (#dc2626)

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| RapidAPI dan moylikni fetch qilish | 20 |
| Moylik gridda ko'rsatish | 12 |
| Advanced filtering (price, location, beds) | 18 |
| Moylik detalyalari modal | 15 |
| Favorite'lar va localStorage | 10 |
| Image carousel | 10 |
| Responsive design | 10 |
| Loader va error handling | 5 |
| **Jami** | **100** |
