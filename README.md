# shopeasy-capstone-
# ShopEasy – E-Commerce Store (MERN)

Customers browse products, manage a cart and place cash-on-delivery orders. Admins manage the catalogue, update order status and view a sales report.

## Stack
- **Backend:** Node, Express, Mongoose (MVC), bcrypt, JWT access + refresh tokens
- **Frontend:** React (Vite), react-router-dom, Fetch API, Context API

## Structure
```
server/  config/ models/ controllers/ routes/ middleware/ utils/ scripts/ server.js
client/  src/{context,components,pages}
postman/ ShopEasy.postman_collection.json
```

## Setup
Requires Node 18+ and MongoDB (local or Atlas).

```bash
# backend
cd server
cp .env.example .env        # then set real secrets and MONGO_URI
npm install
npm run seed                # creates admin@shopeasy.com / Admin@123 and sample products
npm run dev                 # http://localhost:5000

# frontend (new terminal)
cd client
npm install
npm run dev                 # http://localhost:5173 (proxies /api to :5000)
```
Change the seeded admin password before deploying. `.env` is git-ignored; never commit it.

## Requirement map
| Requirement | Where |
|---|---|
| MVC structure | `server/{models,controllers,routes,middleware,config}` |
| Env vars | `server/.env` (ignored), `server/.env.example` |
| bcrypt + JWT access/refresh | `models/User.js`, `controllers/authController.js`, `utils/tokens.js` |
| Protected route | `/api/cart`, `/api/orders` (`middleware/auth.js`) |
| RBAC route | `/api/products` (write), `/api/orders/all`, `/api/reports/sales` (`middleware/role.js`) |
| Validation + relationships | `models/*` (Cart/Order → User, Product) |
| Aggregation | `controllers/reportController.js` |
| Indexes | `Product` (`category+price`, `name`), `Order` (`user+createdAt`), unique `User.email` |
| Error middleware | `middleware/error.js` (400/401/403/404/409/500) |
| Postman | `postman/ShopEasy.postman_collection.json` (import, run top to bottom) |
| React | routing, controlled forms, `AuthContext`/`CartContext`, `ProtectedRoute` (incl. admin) |

## API summary
`POST /api/auth/register|login|refresh|logout`, `GET /api/auth/me` ·
`GET/POST /api/products`, `GET/PUT/DELETE /api/products/:id` (writes admin only) ·
`GET/POST/DELETE /api/cart`, `PUT/DELETE /api/cart/:productId` ·
`POST/GET /api/orders`, `GET /api/orders/:id`, `GET /api/orders/all` (admin), `PATCH /api/orders/:id/status` (admin) ·
`GET /api/reports/sales` (admin)

Note: `cors` is added to the baseline libraries so the API can be called from a deployed frontend.
