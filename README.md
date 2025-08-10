<div align="center">

# ShopifyFYP (Multi‑Store E‑Commerce Platform)

An extensible multi‑tenant e‑commerce platform built with the MERN stack. Users can register, create individual stores, apply themes, manage products, and process orders via a unified dashboard. The backend exposes RESTful APIs for authentication, store lifecycle management, product catalog operations (CRUD, wishlist, ratings), and order placement; the frontend (React) consumes these APIs for an interactive management experience.

</div>

## ✨ Key Features

- Multi‑store (per user) creation & lifecycle (start / stop)
- Theme selection framework (pluggable themes directory)
- Auth (JWT based) with protected routes & user profile endpoint
- Product management: create, update, delete, detail fetch, list (paginated potential), wishlist, ratings
- Image upload (Multer disk storage with UUID file naming)
- Order placement & retrieval per store / user context
- Store dashboard foundations (orders, inventory overview)
- Clean separation of routes, controllers, models, middleware
- Environment‑driven configuration (MongoDB URI, JWT secret, port)
- Production static serving & image hosting via Express static middleware

## 🧱 Tech Stack

- Frontend: React (TypeScript/Tailwind config present) *(located in `front_end/`)*
- Backend: Node.js, Express.js
- Database: MongoDB (Mongoose ODM)
- Auth: JWT (stateless) + custom middleware
- File Handling: Multer (disk storage)
- Utility & Support: dotenv, cors, express-async-handler, uuid, slugify

## 🏗️ Architecture Overview

```mermaid
graph TD;
	Browser[Frontend (React)] -->|HTTPS / JSON| API[Express Server];
	API --> Auth[Auth Middleware];
	API --> Routes[Route Layer];
	Routes --> Ctrls[Controllers];
	Ctrls --> Models[(Mongoose Models)];
	Models --> MongoDB[(MongoDB Cluster)];
	Ctrls --> Storage[Images (Disk)];
	subgraph Multi-Store Logic
		Ctrls --> StoreThemes[Themes Directory];
	end
	User -->|JWT| Auth;
```

### Request Flow
Client → Route (e.g. `/api/product`) → Controller → Model (DB) → Response JSON. Middleware (auth, error) intercepts as needed.

## 📂 Repository Structure (Excerpt)

```
backend/
	config/db.js           # Mongo connection helper
	server.js              # Express bootstrap & route mounting
	routes/                # REST endpoint definitions
	controlers/            # (sic) Business logic handlers
	middleware/            # Auth & error handling
	models/                # Mongoose schemas (not all shown here)
	themes/                # Theme assets / templates
	images/                # Uploaded product images (served statically)
front_end/               # React frontend (TS + Tailwind)
images/                  # Additional assets
```

## 🔌 API Endpoints (Current)

Base URL: `http://localhost:<PORT>/api`

| Domain    | Method | Path                          | Auth | Description |
|-----------|--------|-------------------------------|------|-------------|
| Users     | POST   | `/users`                      | ❌   | Register new user |
| Users     | POST   | `/users/login`                | ❌   | Login (returns JWT) |
| Users     | GET    | `/users/me`                   | ✅   | Fetch current user profile |
| Products  | POST   | `/product/addProduct`         | ✅   | Create product |
| Products  | PUT    | `/product/:id`                | ❌*  | Update product (should be protected) |
| Products  | DELETE | `/product/:id`                | ❌*  | Delete product (should be protected) |
| Products  | GET    | `/product/:id`                | ❌   | Get single product |
| Products  | POST   | `/product/`                   | ❌   | List / filter products |
| Products  | PUT    | `/product/wishlist`           | ✅   | Add/remove wishlist item |
| Products  | PUT    | `/product/rating`             | ✅   | Rate product |
| Orders    | POST   | `/order/placeOrder`           | ❌*  | Create order (recommend protect) |
| Orders    | GET    | `/order/getOrders/:id`        | ❌*  | Get orders by user/store (recommend protect) |
| Stores    | GET    | `/stores/getStores/:id`       | ✅   | List stores for a user |
| Stores    | POST   | `/stores/createNew`           | ✅   | Create new store |
| Stores    | GET    | `/stores/start/:id`           | ❌*  | Start store (recommend protect) |
| Stores    | GET    | `/stores/stop`                | ✅   | Stop store |
| Setup     | POST   | `/completeSetup/completeSetup`| ❌   | Complete initial setup |
| Setup     | POST   | `/completeSetup/install/:id`  | ❌   | Install resources |
| Setup     | POST   | `/completeSetup/start/:id`    | ❌   | Start process |

Legend: ✅ = JWT required; ❌* = currently open in code but likely should be protected (security hardening recommended).

## 🔐 Example `.env` Configuration

```
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://localhost:27017/shopifyfyp
JWT_SECRET=replace_with_strong_secret
```

## 🚀 Getting Started

### Prerequisites
- Node.js (>= 18)
- MongoDB instance (local or cloud)

### Install (Root Backend)
```
npm install
```

### Run Backend (Dev)
```
npm run start
```
This loads `backend/server.js` with `nodemon`.

### Frontend Setup (if not yet bootstrapped)
```
cd front_end
npm install
npm run dev   # or npm start depending on config
```

### Directory Permissions
Ensure `backend/images/` exists and is writable for uploads.

### Testing API Quickly (Example)
```
curl -X POST http://localhost:5000/api/users \
	-H "Content-Type: application/json" \
	-d '{"name":"Test","email":"test@example.com","password":"Passw0rd!"}'
```

## 🧪 Future Enhancements (Suggestions)
- Add role-based authorization (admin vs store owner)
- Harden currently unprotected routes (Products / Orders / Store start)
- Introduce pagination + filtering for product listing endpoint
- Add unit/integration tests (Jest / Supertest)
- Implement CDN or object storage for images (S3 / Cloudinary)
- Add GraphQL gateway for composed queries (optional)
- CI pipeline (GitHub Actions) for lint, test, build, deploy

## 🖼️ Screenshots / Demo (Placeholders)

| Dashboard | Product List | Store Creation |
|-----------|--------------|----------------|
| ![Dashboard](docs/images/dashboard.png) | ![Products](docs/images/products.png) | ![Create Store](docs/images/create-store.png) |

Add real screenshots under `docs/images/` and update paths.

## 📄 License

This project currently lists the license as **ISC** (see `package.json`). If code was derived from third-party sources, ensure original license terms are preserved and proper attribution is maintained. Replace or augment this section with the actual license text in `LICENSE`.

## 🙏 Attribution & Ethics

If any portion of this codebase originated from external repositories, keep original author credits and comply with their licenses. Removing attribution from copied code is not recommended and may violate license terms.

## 🤝 Contributing
1. Fork repository
2. Create feature branch (`feat/xyz`)
3. Commit with conventional messages
4. Open PR with description / screenshots

## 🛡️ Security Notes
- Always protect modification endpoints
- Validate file uploads (MIME / size)
- Regenerate & rotate `JWT_SECRET` if exposed
- Sanitize user input (express-validator already included but not yet fully wired in all routes)

## 📬 Contact
Open an issue or start a discussion for feature requests, bugs, or enhancement proposals.

---

> Prepared for a professional open-source presentation. Update sections (screenshots, hardening notes, models) as the project evolves.
