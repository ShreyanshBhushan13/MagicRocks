# MagicRocks.com — Full-Stack MERN Real Estate Marketplace

A full-stack real estate marketplace web application built with **MongoDB, Express.js, React 18 (Vite), and Node.js**, featuring **JWT + Google OAuth (Firebase)** authentication, multi-criteria property search, listing CRUD, and cloud image uploads.

## Key Features
- **Authentication & Route Protection:** Email/password authentication with `bcryptjs` + HTTP-only **JWT** cookies, plus **Google OAuth** via Firebase.
- **Property Listings & Image Uploads:** Create, edit, and delete property listings with multi-image uploads, pricing/discount rules, amenities (parking, furnished), and sale/rent tags.
- **Multi-Criteria Search & Filtering:** Search and filter properties by keyword, listing type (rent/sale), parking, furnished status, offers, and sort order with pagination.
- **Responsive UI & State Management:** Built with **React 18**, **Tailwind CSS**, **Redux Toolkit** (`redux-persist`), and **Swiper** image carousels.

## Tech Stack
| Layer | Technology |
| --- | --- |
| **Frontend** | React 18, Vite 5, Redux Toolkit, React Router 6, Tailwind CSS |
| **Backend** | Node.js, Express.js, JWT, bcryptjs, cookie-parser |
| **Database** | MongoDB, Mongoose |
| **Auth & Media** | Firebase (Google OAuth & Image Storage) |

## Running Locally
1. Install dependencies:
   ```bash
   npm install
   npm install --prefix client
   ```
2. Configure environment variables in `.env` (`MONGO`, `JWT_SECRET`) and `client/.env` (`VITE_FIREBASE_API_KEY`).
3. Start the backend and frontend:
   ```bash
   npm run dev
   # In a separate terminal:
   npm run dev --prefix client
   ```
