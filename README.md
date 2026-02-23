# SkillBridge 🌿

> **Bridging the gap between student talent and real-world opportunity.**

SkillBridge is a full-stack platform that connects college students with companies for micro-internships and project-based work, enables peer-to-peer skill trading, tracks progress through a SkillScore system, and issues verifiable certificates — all in one place.

---

## 🚀 Features

- **Project Marketplace** — Students browse and apply to real micro-internship projects posted by companies
- **SkillTrade** — Peer-to-peer skill exchange with AI-powered compatibility matching
- **Certificate Generator** — 3 professional certificate templates (SkillTrade, Project, Course) with live preview and PDF export
- **SkillScore** — Dynamic scoring system tracking student growth across projects, trades, and courses
- **University Dashboard** — NAAC-ready analytics dashboard for institutions
- **Payments & Escrow** — Razorpay-integrated payment system with escrow protection
- **Mentor Directory** — Book sessions with industry mentors
- **Verified Certificates** — Tamper-proof certificates with unique IDs and a public verify endpoint

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JavaScript (SPA with client-side routing) |
| Backend | Node.js + Express.js |
| Database | MongoDB + Mongoose ODM |
| Authentication | JWT (JSON Web Tokens) + bcrypt |
| File Storage | Cloudinary |
| Payments | Razorpay |
| Fonts | Syne, DM Sans, Playfair Display, Cormorant Garamond |
| Deployment | Railway / Render (Backend) · Vercel (Frontend) · MongoDB Atlas |

---

## 📁 Project Structure

```
skillbridge/
│
├── skillbridge-frontend.html     # Complete SPA frontend (10 pages)
├── README.md                     # You are here
│
├── /backend (planned)
│   ├── /routes
│   │   ├── auth.js
│   │   ├── projects.js
│   │   ├── certificates.js
│   │   ├── skilltrade.js
│   │   ├── payments.js
│   │   └── ...
│   ├── /models
│   ├── /middleware
│   └── server.js
```

---

## 🖥️ Pages & Modules

| Page | Description |
|------|-------------|
| Landing | Hero, features, testimonials, sign up CTA |
| Dashboard | SkillScore, active projects, quick stats |
| Browse Projects | Filter & apply to micro-internship projects |
| SkillTrade | Match with peers, schedule sessions, earn credits |
| Certificates | View, download, share & verify earned certificates |
| Certificate Generator | Generate SkillTrade / Project / Course certificates |
| Profile | Academic info, skills, portfolio links |
| Notifications | Real-time updates with unread indicators |
| Payments | Earnings, withdrawals, subscription plans |
| Uploads | Document management with Cloudinary |
| Mentors | Browse and book industry mentor sessions |
| University Dashboard | NAAC analytics, student performance export |

---

## ⚙️ Getting Started

```bash
# Clone the repository
git clone https://github.com/nithin111124/skillbridge.git
cd skillbridge

# Open the frontend directly in your browser
open skillbridge-frontend.html

# OR serve it locally
npx serve .
```

> Backend setup instructions will be added once the Express server is scaffolded.

---

## 🔐 Environment Variables (Backend)

```env
PORT=5000
MONGO_URI=your_mongodb_atlas_uri
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

---

## 👥 Contributors

<table>
  <tr>
    <td align="center">
      <b>Nithin</b><br/>
      <a href="https://github.com/nithin111124">@nithin111124</a><br/>
      <sub>Project Lead & Full Stack Developer</sub>
    </td>
    <td align="center">
      <b>Deekshith KB</b><br/>
      <a href="https://github.com/DeekshithKB">@DeekshithKB</a><br/>
      <sub>Frontend Developer & UI/UX Design</sub>
    </td>
    <td align="center">
      <b>Samuel VS</b><br/>
      <a href="https://github.com/samuel7888">@samuel7888</a><br/>
      <sub>Backend Developer & Database Architect</sub>
    </td>
    <td align="center">
      <b>Antony Joseph</b><br/>
      <a href="https://github.com/Antony648">@Antony648</a><br/>
      <sub>API Integration & Authentication</sub>
    </td>
    <td align="center">
      <b>Nandkishore S</b><br/>
      <a href="https://github.com/nkishore-s">@nkishore-s</a><br/>
      <sub>Certificate System & SkillTrade Module</sub>
    </td>
  </tr>
</table>

---

## 📄 License

This project is built for academic and demonstration purposes as part of a college project submission.

---

<div align="center">
  <b>Built with 💚 by Team SkillBridge</b><br/>
  <sub>Turning student potential into verified achievements</sub>
</div>
