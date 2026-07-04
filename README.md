# 🌷 Petal & Paper — Aesthetic Stationery Experience (MERN)

A full-stack MERN application extending the original quiz/shop app with **Tinder-style quiz UI, dreamy Pinterest moodboard, personal profile, JWT authentication, GSAP microinteractions, and a taste-drift tracking system**.

```
stationery/
├── client/          # Vite + React + Tailwind + GSAP
├── server/          # Express + MongoDB + JWT + bcrypt
└── README.md
```

## Quick start

You'll need **Node 18+** and a running **MongoDB** instance (local or Atlas).

### 1. Backend

```bash
cd server
cp .env.example .env           # then edit .env and set MONGO_URI + JWT_SECRET
npm install
npm run dev                    # starts http://localhost:5000
```

### 2. Frontend

In a second terminal:

```bash
cd client
npm install
npm run dev                    # starts http://localhost:5173
```

Vite proxies `/api/*` → `http://localhost:5000`, so you don't need to set `VITE_API_URL` in dev.

Visit **http://localhost:5173** and you're in.

---

## What's in each add-on

| Add-on | Where it lives |
|---|---|
| **1. Tinder-style swipe quiz** | `client/src/pages/QuizPage.jsx` + `client/src/components/SwipeCard.jsx` — drag physics with GSAP enter/exit, card stack, right/left/up gestures that feed `applySwipe()` in `utils/scoring.js`. |
| **2. Pinterest moodboard** | `client/src/pages/MoodboardPage.jsx` — CSS-column masonry, HTML5 drag-reorder synced to server via `reorderWishlist`, GSAP floating animations, 5 pastel theme switcher wired to `/api/users/theme`. |
| **3. Dreamy profile** | `client/src/pages/ProfilePage.jsx` + new route `/profile` — avatar, personality badge derived from latest taste snapshot, past orders, animated taste bars, taste-drift banner. Protected route. |
| **4. JWT authentication** | `server/controllers/authController.js`, `server/middleware/auth.js`, `server/models/User.js` (bcrypt `pre-save` hash) + `client/src/context/AuthContext.jsx` + `LoginPage.jsx` / `SignupPage.jsx` + `ProtectedRoute.jsx`. Token persisted in `localStorage` and validated on boot via `GET /api/auth/me`. |
| **5. GSAP microinteractions** | `components/FlyToCart.jsx` (timeline arc + cart-icon bounce), `ProductCard.jsx` (mouse-tracked tilt), `SwipeCard.jsx` (drag rotation, exit throw), `App.jsx` (route fade/slide), `QuizPage.jsx` action buttons (hover pop). |
| **6. Taste drift** | `utils/scoring.js` → `computeTasteDrift()` compares current normalized scores to the previous snapshot stored in Mongo (`tasteHistory` array on User). Surfaced as an insight banner on `/results` and on `/profile`. |

## API

All endpoints return JSON. Protected ones require `Authorization: Bearer <jwt>`.

### Auth
| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/api/auth/register` | `{ name, email, password, avatar? }` | Returns `{ user, token }`. Rejects duplicate emails and passwords < 6 chars. |
| POST | `/api/auth/login` | `{ email, password }` | Returns `{ user, token }`. |
| GET  | `/api/auth/me` | — | Returns `{ user }` for the bearer. Used to rehydrate the session on page load. |

### User state (all protected)
| Method | Path | Body | Returns |
|---|---|---|---|
| GET  | `/api/users/state` | — | `{ cart, wishlist, orders, tasteHistory, moodboardTheme, user }` |
| PUT  | `/api/users/cart` | `{ cart: [...] }` | Replaces entire cart |
| PUT  | `/api/users/wishlist` | `{ wishlist: [...] }` | Replaces entire wishlist (also used for drag-reorder) |
| PUT  | `/api/users/theme` | `{ theme: "blush" }` | One of `blush\|lavender\|cream\|mint\|sunset` |
| POST | `/api/users/taste` | `{ scores, primary }` | Appends a taste snapshot; capped at 20 entries. |
| POST | `/api/users/orders` | `{ items, total }` | Creates an order, clears cart. |

## Data model (Mongo)

```js
User {
  name, email (unique, lowercased), password (bcrypt),
  avatar, moodboardTheme,
  cart:          [{ itemId, kind, name, emoji, color, accent, price, cat, qty }],
  wishlist:      [{ itemId, kind, ..., order }],
  orders:        [{ items, total, placedAt, status }],
  tasteHistory:  [{ scores: { kawaii, floral, minimal, dark, vintage }, primary, takenAt }],
  timestamps: true
}
```

## How the existing logic was preserved

- **Quiz scoring** — the 100-question pool + 5-dimension `{kawaii, floral, minimal, dark, vintage}` scoring is untouched. The Tinder UI calls `applySwipe()` which wraps the original weighting math (right = 1×, up = 1.5×, left = −0.5× clamped at 0).
- **Template ranking** — `rankTemplates()` in `utils/scoring.js` runs the same cosine similarity over the 5 style dimensions and returns the top 15.
- **Shop catalog** — all 50 products with their 5 categories are served as static JSON from `client/src/data/shop.js`. The shop page is independent of auth and quiz.
- **Cart & wishlist** — still in-memory via React context, but now **synced to Mongo when logged in** via a 500ms-debounced `PUT`. Logged-out users get an ephemeral cart.

## Notes on choices

- Cart/wishlist use **debounced full-array PUTs** instead of per-item PATCH endpoints because the client is the source of truth, arrays are small, and this avoids tricky merge logic. 500ms debounce batches rapid qty-button mashing into a single network call.
- The fly-to-cart animation is built with GSAP `timeline()` rather than CSS keyframes because we need the exit coordinates (the cart icon position) computed at click-time.
- Moodboard heights are seeded from `itemId` hash, not random, so items don't reshuffle their tile heights on every re-render.
- Taste drift considers the **previous** snapshot, not the current. On `/results` we compare to `tasteHistory.slice(0, -1)` because the current quiz has already been pushed by the time the page renders.

## Scripts

**Server**
- `npm run dev` — nodemon
- `npm start` — plain node

**Client**
- `npm run dev` — Vite dev server
- `npm run build` — production build → `dist/`
- `npm run preview` — preview the build

---

✿ made with love ✿
