# Mirabror Umarov — GitHub User Analytics Dashboard

**Daraja:** Advanced  
**Loyiha:** GitHub User Analytics Dashboard  
**API:** [GitHub REST API v3](https://docs.github.com/en/rest) — bepul, kalit kerak emas

---

## Loyiha Haqida

GitHub user statistikasini ko'rsatuvchi professional analytics dashboard yarating. Username kiritish orqali user'ning repositories, stars, followers, contributions, va languages'ni analiz qilish. Real API integration, complex calculations, Chart.js visualizations'ni qo'llab-quvvatlang.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **GitHub username qidiruv** — input paneli:
  - Username input
  - "Search" tugmasi yoki Enter
  - API'ga so'rov yuborish
- [ ] **User profile card** — API dan olish:
  - Avatar (rasm)
  - Nomi
  - Bio
  - Followers count
  - Following count
  - Public repos count
  - Location
  - Company
  - Website link
- [ ] **Metric cards** — asosiy statistika:
  - Total repositories
  - Total stars (barcha repos'dagi)
  - Followers
  - Following
  - Public gists
- [ ] **Top repositories** — table formatida:
  - Repo nomi (link orqali)
  - Stars soni (yulduzlar)
  - Forks
  - Language
  - Description
  - Last updated
- [ ] **Languages chart** — Pie chart (Chart.js):
  - Qaysi programming languages ishlatilgan
  - Necha martaligi (repositories)
  - Har language uchun turli rang
- [ ] **Stars distribution chart** — Bar chart:
  - Top 10 repo'lari stars soni bo'yicha
  - X-axis: repo names
  - Y-axis: stars count
- [ ] **Contribution graph** — heatmap (opsional):
  - Oxirgi yilning contribution activity
  - Qalasin intensity
- [ ] **Most used languages** — Table:
  - Language nomi
  - Repository count
  - Percentage
- [ ] **Repository types filter**:
  - All repositories
  - Only forks (exclude)
  - Sorted by stars
  - Sorted by last updated
- [ ] **User not found** — error handling:
  - "Foydalanuvchi topilmadi" xabari
  - Tekshiring va yana urinib ko'ring
- [ ] **Loading state** — spinner ko'rinsin
- [ ] **Responsive design** — dashboard mobile'da responsive
- [ ] **Dark theme** — GitHub dark theme
- [ ] **GitHub link** — user profile'ga link

---

## Foydalaniladigan API Manzillari

```
GET https://api.github.com/users/{username}
  → User informatsiyasi

GET https://api.github.com/users/{username}/repos
  ?sort=stars
  &order=desc
  &per_page=100
  → User repositories

GET https://api.github.com/users/{username}/followers
  → Followers list

GET https://api.github.com/users/{username}/following
  → Following list
```

**User Response:**
```json
{
  "login": "octocat",
  "id": 1,
  "avatar_url": "https://...",
  "name": "The Octocat",
  "bio": "There once...",
  "followers": 3938,
  "following": 9,
  "public_repos": 2,
  "location": "San Francisco",
  "company": "GitHub",
  "blog": "https://github.blog",
  "updated_at": "2011-01-26T19:01:12Z"
}
```

**Repo Response:**
```json
{
  "id": 1296269,
  "name": "Hello-World",
  "full_name": "octocat/Hello-World",
  "description": "This your first repo!",
  "stargazers_count": 80,
  "forks_count": 9,
  "language": "JavaScript",
  "updated_at": "2011-01-26T19:01:12Z",
  "html_url": "https://github.com/octocat/Hello-World"
}
```

---

## Figma Dizayn Maslahatları

1. **Search Header** — Username input + Search button
2. **Profile Card** — Avatar, nomi, stats (followers, repos)
3. **Metrics Grid** — 5-6 ta karta asosiy statistika uchun
4. **Charts Section** — Pie chart (languages), Bar chart (top repos)
5. **Repos Table** — Detailed repos list

Ranglar: Dark (#0f172a), Card (#1e293b), Primary (#667eea)

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| GitHub username qidiruv | 10 |
| User profile ma'lumotlarini olish | 15 |
| User repositories fetch qilish | 15 |
| Top repositories table | 12 |
| Languages chart (Pie) | 12 |
| Stars distribution chart (Bar) | 10 |
| Metrics cards va statistics | 12 |
| Error handling (user not found) | 5 |
| Responsive design | 5 |
| Dark theme styling | 4 |
| **Jami** | **100** |
