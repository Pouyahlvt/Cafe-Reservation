# ☕ Cafe Reservation

A modern, full-stack cafe reservation platform built with **Next.js, TypeScript, Tailwind CSS, and PostgreSQL**.

Cafe Reservation provides an interactive experience where customers can explore the cafe, view its menu, select their preferred reservation details, and book a table through a streamlined reservation process.

**[Live Demo](https://cafe-reservation-pouya.vercel.app/)** · **[GitHub Repository](https://github.com/Pouyahlvt/Cafe-Reservation)**

---

## 📸 Project Preview

<!-- Replace the placeholder below with your project screenshot -->

<div align="center">
  <img src="public/screenshot/homepage.png" alt="Cafe Reservation Website Preview" width="100%" />
</div>

---

## ✨ Features

- **Online Reservations** — A complete table reservation experience.
- **Email Verification** — Secure email verification using a six-digit OTP code.
- **Interactive Table Selection** — Visual cafe floor plan for choosing a table.
- **Guest Management** — Select the number of adults and children.
- **Reservation Scheduling** — Choose your preferred reservation date and meal period.
- **Database Integration** — Store and manage reservation information using PostgreSQL.
- **Reservation Confirmation** — Confirmation flow with a unique reservation reference.
- **Dynamic Menu** — Explore the cafe menu.
- **Responsive Design** — Optimized for desktop, tablet, and mobile devices.
- **Animations** — Smooth, interactive animations powered by GSAP.

---

## 🛠️ Tech Stack

| Technology      | Purpose         |
| --------------- | --------------- |
| Next.js 16      | React framework |
| React 19        | UI development  |
| TypeScript      | Type safety     |
| Tailwind CSS 4  | Styling         |
| GSAP            | Animations      |
| Neon PostgreSQL | Database        |
| Resend          | Email delivery  |
| Lucide React    | Icons           |
| Vercel          | Deployment      |

---

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/Pouyahlvt/Cafe-Reservation.git
```

### 2. Navigate to the project directory

```bash
cd Cafe-Reservation
```

### 3. Install dependencies

```bash
pnpm install
```

### 4. Configure environment variables

Create a `.env.local` file in the root directory and add the required credentials:

```env
DATABASE_URL=your_neon_database_url
RESEND_API_KEY=your_resend_api_key
```

Make sure your Neon database is configured and your Resend API key is valid.

### 5. Start the development server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```text
Cafe-Reservation/
│
├── public/              # Static assets and images
│
├── src/
│   ├── app/             # Next.js App Router and pages
│   ├── components/      # Reusable UI components
│   └── lib/             # Database and utility logic
│
├── .env.local           # Environment variables
├── package.json
├── pnpm-lock.yaml
├── next.config.ts
└── README.md
```

---

## 🎯 Project Goals

This project was developed as a practical learning experience to strengthen my skills in modern frontend and full-stack development.

Throughout its development, I focused on:

- Building a complete user-facing reservation workflow.
- Working with database integration and server-side functionality.
- Implementing email-based verification.
- Creating interactive and responsive interfaces.
- Improving user experience through animations and thoughtful UI design.
- Understanding how to build and deploy a production-oriented Next.js application.

---

## 🌐 Deployment

The project is deployed on Vercel.

**Live Website:**  
https://cafe-reservation-pouya.vercel.app/

---

## 👨‍💻 Author

**Pouya Halavat**

Frontend Developer | Next.js | React | TypeScript

- **GitHub:** [@Pouyahlvt](https://github.com/Pouyahlvt)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/pouya-halavat-phlvt/)

---

<p align="center">
  Designed and developed with ☕ by Pouya Halavat
</p>
