# NativeEn — Elevating Language Education

NativeEn is a state-of-the-art language learning platform designed to provide a premium, intelligent, and seamless educational experience. Built with modern web technologies, NativeEn focuses on user-centric design, robust authentication, and high-performance course management.

---

## ✨ Features

- **Premium UI/UX**: A modern, "glassmorphic" design system using an Indigo & Violet color palette, optimized for focus and elegance.
- **Smart Authentication**: Secure and fluid login, registration, and OTP-based verification flows.
- **Personalized Profiles**: Comprehensive user profile management with bio, contact info, and customization.
- **Dynamic Course Discovery**: Intelligent course gallery and cataloging system powered by Redux state management.
- **Responsive Architecture**: Fully optimized for desktop and mobile devices.

---

## 🚀 Tech Stack

### Frontend
- **Framework**: [React 19](https://reactjs.org/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **State Management**: [Redux Toolkit](https://redux-toolkit.js.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) with a custom premium design system.
- **Routing**: [React Router 7](https://reactrouter.com/)
- **HTTP Client**: [Axios](https://axios-http.com/)

### Backend
- **Platform**: [Node.js](https://nodejs.org/)
- **Framework**: [Express.js](https://expressjs.com/)
- **Database**: [MongoDB](https://www.mongodb.com/)
- **Authentication**: JWT (JSON Web Tokens) with secure cookie/session support.

---

## 📂 Project Structure

```text
NativeEn/
├── FrontEnd(ReactJs)/     # React Application
│   ├── src/
│   │   ├── components/    # Reusable UI & Layout components
│   │   ├── pages/         # High-level page components
│   │   ├── store/         # Redux Toolkit slices & store config
│   │   ├── styles/        # Global CSS & Design System
│   │   └── util/          # API & Axios customizations
│   └── tailwind.config.js # Custom design tokens
└── BackEnd(ExpressJs)/    # Express API Service
    ├── src/
    │   ├── controllers/   # Request handlers
    │   ├── services/      # Business logic & Database interactions
    │   ├── models/        # Mongoose schemas
    │   └── routes/        # API route definitions
    └── .env               # Configuration
```

---

## 🛠️ Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB (Running locally or via Atlas)

### 1. Clone the repository
```bash
git clone https://github.com/your-repo/native-en.git
cd native-en
```

### 2. Set up the Backend
```bash
cd "BackEnd(ExpressJs)"
npm install
# Configure your .env file
npm start
```

### 3. Set up the Frontend
```bash
cd "FrontEnd(ReactJs)"
npm install
npm run dev
```

---

## 🎨 Design System

NativeEn utilizes a custom-built design system defined in `global.css` and `tailwind.config.js`:
- **Primary Colors**: Indigo (`#7c3aed`) & Electric Violet.
- **Accent Colors**: Sky Blue & Slate.
- **Typography**: *Outfit* for a modern display and *Plus Jakarta Sans* for clean interface text.
- **Special Effects**: Glass-blur panels, mesh gradients, and sophisticated micro-animations.

---

## 📝 License

This project is part of the **CNPMM** course curriculum. All rights reserved.

---

Developed with ❤️ by the NativeEn Team.
