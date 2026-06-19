# ⚛️ Smart Library — User Portal (React)

> **This is the member-facing portal of the Smart Library Management System.**
> It works together with two other projects to form a complete full-stack application:
> - ⚙️ [REST API (ASP.NET Core)](https://github.com/MoinUddin-Mahamud/smart-library-api) — backend powering all data and auth
> - 🔷 [Angular Admin Interface](https://github.com/MoinUddin-Mahamud/library-admin-angular) — for librarians and staff

---

## 🧠 About the System

The **Smart Library Management System** is a full-stack platform built as a group final project. This portal is the **member self-service interface** — members can browse the catalog, borrow books, track their history, manage reservations, pay fines, and download their reports as PDF.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 19 |
| Language | TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS v4 |
| HTTP | Axios |
| Routing | React Router v7 |
| Notifications | React Hot Toast |
| PDF Export | jsPDF + html2canvas |
| Carousel | Swiper.js |

---

## ✨ Key Features

### 🏠 Home & Browse
- Landing page with featured books carousel
- Browse full book catalog with search and filters
- Book detail page with edition info and availability

### 👤 Member Account
- Register and login (JWT auth)
- Member dashboard with borrowing overview
- Profile management
- Membership status and type info

### 📖 Borrowing & Reservations
- Borrow request submission (pending admin approval)
- Reservation placement for unavailable books
- Borrowing history with return status
- Pending approval and rejection status pages

### 💳 Fines & Payments
- View outstanding fines
- Fine payment flow

### 🔔 Notifications
- In-app notification center

### 📄 PDF Report
- Member report export as downloadable PDF (jsPDF + html2canvas)

---

## 📁 Project Structure

```
src/
├── pages/              # Full page views (Home, Browse, Dashboard, etc.)
├── components/         # Reusable UI components
├── api/                # Axios API call functions
├── context/            # React Context (Auth, etc.)
├── hooks/              # Custom React hooks
├── routes/             # Route definitions and guards
├── types/              # TypeScript interfaces
├── utils/              # Helper functions
└── styles/             # Global styles
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) v18+

### Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/MoinUddin-Mahamud/library-user-react.git
   cd library-user-react
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure API URL**

   Create a `.env` file in the root:
   ```env
   VITE_API_BASE_URL=http://localhost:5200
   ```

4. **Run the dev server**
   ```bash
   npm run dev
   ```

5. **Open in browser**
   ```
   http://localhost:5173
   ```

> ⚠️ Make sure the [API](https://github.com/MoinUddin-Mahamud/smart-library-api) is running first.

---

## 👨‍💻 Author

**Moin Uddin Mahamud**
- GitHub: [@MoinUddin-Mahamud](https://github.com/MoinUddin-Mahamud)

---

## 👥 Related Repositories

| Project | Repo | Description |
|---|---|---|
| ASP.NET Core API | [smart-library-api](https://github.com/MoinUddin-Mahamud/smart-library-api) | Backend REST API |
| Angular Admin Panel | [library-admin-angular](https://github.com/MoinUddin-Mahamud/library-admin-angular) | Staff & admin interface |