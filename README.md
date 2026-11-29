# CampusFind — Campus Lost and Found Portal

A responsive full-stack web application prepared for the Sai University **Web Technology and Internet Programming – Individual Project**. It uses HTML5, CSS3, JavaScript ES6+, Node.js, Express and MongoDB.

## Features
- Responsive home page with item listings, search and category/type filters.
- Registration, login, logout and JWT-protected routes.
- Lost/found reports with optional image upload (JPG, PNG, WEBP, GIF; max 3 MB).
- Item details, owner-only editing/deletion and status updates.
- Claim submission, duplicate-claim prevention, and owner/admin approval or rejection.
- User dashboard for listings, submitted claims and received claims.
- Admin dashboard with report/claim counts and listing-status management.
- Custom feature: date sorting (newest/oldest).
- Ten sample records created by the seed script.
- Postman collection with ten API requests/test cases.

## Requirements
- Node.js 18 or newer and npm
- MongoDB Community Server running locally, or a MongoDB Atlas connection string

## Setup (Windows / VS Code)
1. Extract the ZIP and open the `campus-lost-found` folder in VS Code.
2. Open Terminal in VS Code and run:
   ```bash
   npm install
   ```
3. Copy `.env.example` to `.env` and edit it. Set a long unique `JWT_SECRET`. Set `MONGODB_URI` to your local MongoDB URL or Atlas connection string.
4. Make sure MongoDB is running. For a local installation, the default URL is:
   `mongodb://127.0.0.1:27017/campus_lost_found`
5. Insert demo accounts and ten sample items:
   ```bash
   npm run seed
   ```
6. Start the application:
   ```bash
   npm run dev
   ```
   Or use `npm start`.
7. Open **http://localhost:5000** in your browser.

If PowerShell blocks `npm.ps1`, use the VS Code Command Prompt terminal, or run `npm.cmd install` and `npm.cmd run dev`.

## Demo accounts
| Role | Email | Password |
|---|---|---|
| Admin | admin@saiuniversity.edu.in | Admin@12345 |
| Student | student@saiuniversity.edu.in | Student@123 |

Change both passwords and the JWT secret before any public deployment. Demo accounts are for local evaluation only.

## API overview
All responses are JSON. Protected endpoints require `Authorization: Bearer <token>`.

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/api/auth/register` | Create account | Public |
| POST | `/api/auth/login` | Login and receive token | Public |
| GET | `/api/auth/me` | Current user | Login |
| GET | `/api/items` | Search/list items | Public |
| GET | `/api/items/:id` | Item details | Public |
| POST | `/api/items` | Create report (multipart form; optional `image`) | Login |
| GET | `/api/items/mine` | My reports | Login |
| PATCH | `/api/items/:id` | Update own report/status | Owner/Admin |
| DELETE | `/api/items/:id` | Delete own report | Owner/Admin |
| GET | `/api/items/admin/all` | All reports | Admin |
| POST | `/api/claims` | Submit a claim | Login |
| GET | `/api/claims/mine` | Claims I submitted | Login |
| GET | `/api/claims/received` | Claims on my reports | Login |
| PATCH | `/api/claims/:id` | Approve/reject claim | Item owner/Admin |
| GET | `/api/claims/admin/all` | All claims | Admin |
| GET | `/api/health` | Health check | Public |

## Postman testing
1. Import `postman/CampusFind.postman_collection.json` into Postman.
2. Set `baseUrl` to `http://localhost:5000`.
3. Run the login request to save a token in the collection/environment variable `token` (or register a new account first).
4. Run the item-list request. For requests that need an item ID, copy an `_id` from the response and set `itemId`.
5. Run the create-item request with an authenticated token. For a multipart image test, choose **form-data** and provide the required fields; `image` is optional.
6. Save screenshots of successful and unsuccessful test results for the submission evidence.

## Database collections
- **users**: name, email, password hash, role, timestamps.
- **items**: title, category, description, location, date, listing type, status, optional image path, owner, timestamps.
- **claims**: item reference, claimant reference, explanation, status, timestamps.

## Deployment checklist
- Provision MongoDB Atlas or another approved persistent MongoDB database.
- Deploy the Node app to an instructor-approved host (for example Render/Railway if permitted).
- Configure `MONGODB_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `CLIENT_ORIGIN`, and admin credentials as environment variables.
- Do not commit `.env` or real user data. Use persistent storage or cloud object storage for uploaded images; local uploads may be ephemeral on some hosts.
- Use HTTPS, rotate demo credentials, test all APIs and add the final deployed URL to the report.

## Important academic note
This is a working project starter with source code, seed data, report draft and Postman tests. You must run it with your own MongoDB, verify it, capture genuine screenshots, deploy it if required, and be prepared to explain/modify the code in your individual viva. The report intentionally identifies deployment screenshots and test execution evidence as items to be completed after running the app; it does not claim that a deployment or Postman run has already occurred.
