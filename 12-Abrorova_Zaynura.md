# Abrorova Zaynura — Project Management Tool (GitHub Projects)

**Daraja:** Advanced  
**Loyiha:** Collaborative Project Management (GitHub API)  
**API:** [GitHub REST API v3](https://docs.github.com/en/rest) — bepul, kalit kerak emas

---

## Loyiha Haqida

GitHub repositories'ni projects sifatida ishlatib, kanban board kabi project management dashboard yarating. API dan user repositories, issues, pulls'ni olish, ularni kanban board'da organize qilish, va progress kuzatish. Real API integration, complex state management, va collaborative workflow'ni o'rganasiz.

---

## Amalga Oshirilishi Kerak Bo'lgan Xususiyatlar

- [ ] **GitHub username qidiruv** — setup:
  - Username input
  - "Load Projects" tugmasi
  - API'dan user repositories'ni olish
- [ ] **Repositories as projects** — API dan:
  - Repo name
  - Repo description
  - Stars count
  - Open issues count
  - Language
  - Last updated date
- [ ] **Kanban board** — 4 ta column:
  - **Backlog** — barcha open issues
  - **Todo** — selected issues
  - **In Progress** — assigned/started issues
  - **Done** — closed issues
  - Har column'da issue card'lar
- [ ] **Issue/Task card** — har issue'da:
  - Issue number (#123)
  - Title
  - Priority (inferred from label)
  - Status label
  - Author
  - Assignee (agar mavjud)
  - Created date
- [ ] **Issues display** — repository tanlansa:
  - API'dan repository issues'ni fetch qiling
  - Har issue kartada ko'rsatish
  - Issue title, number, status
- [ ] **Issue details modal** — issue'ni bosing:
  - Full issue title
  - Description
  - Author
  - Assignee(s)
  - Labels
  - Comments count
  - Created/Updated dates
  - GitHub link (open in new tab)
- [ ] **Drag & drop** — issues kanban board'da:
  - Backlog → Todo → In Progress → Done
  - Smooth animation
  - Status change simulate (localStorage'da save)
- [ ] **Priority filtering** — issue labels:
  - "Priority: High" (qizil)
  - "Priority: Medium" (saryo)
  - "Priority: Low" (yashil)
  - Priority badge ko'rinsin
- [ ] **Repository selector** — dropdown:
  - User'ning barcha repositories
  - Select qiling → issues load bo'lsin
  - Repository stats ko'rinsin (stars, open issues)
- [ ] **Issues search** — board'da qidiruv:
  - Issue title bo'yicha filter
  - Real-time filtering
- [ ] **Issue count** — har column'da:
  - "Backlog (8)"
  - "Todo (3)"
  - "In Progress (2)"
  - "Done (15)"
- [ ] **Statistics dashboard** — repository level:
  - Total open issues
  - Closed issues (done)
  - Pull requests count
  - Stars
  - Forks
  - Last activity
- [ ] **Project progress** — visual:
  - Progress bar: Done / Total
  - Percentage (necha foiz tugallangan)
- [ ] **Contributors** (opsional) — repository contributors:
  - Top 5 contributors
  - Contribution count
  - Avatar's
- [ ] **Milestones view** (opsional):
  - Repository milestones (agar mavjud)
  - Progress towards milestone
- [ ] **localStorage integration**:
  - Board state (drag-drop changes)
  - Selected repository
  - User preferences
- [ ] **GitHub link** — har issue'ga:
  - "Open in GitHub" link
  - New tab'da ochilsin
- [ ] **Responsive design** — mobile kanban
- [ ] **Dark theme** — GitHub dark style
- [ ] **Error handling** — repo not found, API rate limit

---

## Foydalaniladigan API Manzillari

```
GitHub REST API:

1. Get user repositories:
   GET https://api.github.com/users/{username}/repos
   ?sort=updated&per_page=30

2. Get repository issues:
   GET https://api.github.com/repos/{owner}/{repo}/issues
   ?sort=updated&state=all&per_page=100

3. Get specific issue:
   GET https://api.github.com/repos/{owner}/{repo}/issues/{issue_number}

4. Get issue comments:
   GET https://api.github.com/repos/{owner}/{repo}/issues/{issue_number}/comments

5. Get repository details:
   GET https://api.github.com/repos/{owner}/{repo}

6. Get pull requests:
   GET https://api.github.com/repos/{owner}/{repo}/pulls
   ?state=all&per_page=100
```

**Repository Response:**
```json
{
  "id": 1296269,
  "name": "Hello-World",
  "full_name": "octocat/Hello-World",
  "description": "This your first repo!",
  "stargazers_count": 80,
  "open_issues_count": 0,
  "language": "JavaScript",
  "updated_at": "2011-01-26T19:01:12Z",
  "html_url": "https://github.com/octocat/Hello-World"
}
```

**Issue Response:**
```json
{
  "id": 1,
  "number": 1347,
  "title": "Found a bug",
  "body": "I'm having a problem with this...",
  "user": {
    "login": "octocat",
    "avatar_url": "https://..."
  },
  "assignee": {...},
  "labels": [
    {"name": "Priority: High", "color": "fc2929"}
  ],
  "state": "open",
  "created_at": "2011-04-22T13:33:48Z",
  "updated_at": "2011-04-22T13:33:48Z",
  "comments": 0,
  "html_url": "https://github.com/octocat/Hello-World/issues/1347"
}
```

---

## Figma Dizayn Maslahatları

1. **Repository Selector** — Dropdown + stats card
2. **Kanban Board** — 4 column layout, drag-drop enabled
3. **Issue Card** — Issue number, title, labels, dates
4. **Details Modal** — Full issue description, comments, actions
5. **Statistics** — Dashboard with progress, metrics

Ranglar: 
- Open: Red (#ef4444)
- In Progress: Amber (#f59e0b)
- Done: Green (#10b981)
- Dark: #0f172a

---

## Baholash Mezonlari

| Mezon | Ballar |
|----------|--------|
| GitHub username qidiruv va repos olish | 12 |
| Issues fetch qilish va ko'rsatish | 15 |
| Kanban board 4-column layout | 15 |
| Drag & drop issues between columns | 18 |
| Issue details modal | 12 |
| Priority labels va filtering | 10 |
| Progress bar va statistics | 10 |
| localStorage state persistence | 5 |
| Responsive design | 5 |
| GitHub links va error handling | 3 |
| **Jami** | **100** |
