# CloudCart — Full Stack E-Commerce on AWS Cloud

An open-source MERN marketplace prototype for local shops, product reservations and in-store pickup, with Docker-based local setup and an AWS deployment workflow. Production deployment and operational readiness must be verified independently.

[![CI/CD Pipeline](https://github.com/Sksoham/CloudCart/actions/workflows/deploy.yml/badge.svg)](https://github.com/Sksoham/CloudCart/actions)
![Node](https://img.shields.io/badge/Node.js-20+-339933)
![React](https://img.shields.io/badge/React-18-61DAFB)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20S3%20%7C%20CloudFront-FF9900)

---

## Project Description

**CloudCart** is a cloud-native full-stack e-commerce platform demonstrating real-world software engineering and AWS cloud architecture skills. It includes a complete shopping experience: product browsing, cart management, order placement, JWT authentication, and an admin panel — with a documented AWS deployment workflow.

---

## Features

### Authentication
- Register / Login / Logout with JWT
- HttpOnly cookie + localStorage token dual strategy
- Role-based access control (user / admin)
- Password change with current password verification
- Protected React routes with role guards

### Products
- Browse with full-text keyword search (MongoDB text index)
- Filter by category, min/max price, sort by newest/price/rating
- Product detail with star reviews
- Pagination

### Cart
- Add / remove / update quantity
- Live stock validation
- Free shipping threshold (orders over INR 499)
- Cart badge with item count

### Orders
- Checkout with shipping address form
- COD / UPI / Card payment methods
- Price: items + shipping + 18% GST
- 4-step visual order progress tracker
- Stock deducted on order, restocked on cancellation

### Admin Panel
- Dashboard: revenue stats, order counts, fulfillment bars
- Product CRUD with image URL preview and soft delete
- Inline order/payment status updates
- User management: role toggle, activate/deactivate, delete

### UI/UX
- Dark mode (OS preference + manual toggle)
- Fully responsive (mobile-first)
- Toast notifications
- Loading spinners and pre-React splash screen
- Custom 404 page

---

## Architecture

```
GitHub Repo
    |
    v
GitHub Actions CI/CD
    |           |
    v           v
AWS S3      AWS EC2
(React)   (Node.js API)
    |           |
    v           |
CloudFront      |
(CDN/HTTPS)     |
                v
          MongoDB Atlas
```

| Tier | Technology | Hosting |
|------|-----------|---------|
| Presentation | React 18 + Tailwind CSS | AWS S3 + CloudFront |
| Application | Node.js + Express REST API | AWS EC2 + PM2 |
| Data | MongoDB Atlas (Mongoose) | MongoDB Cloud |
| CI/CD | GitHub Actions | GitHub |

---

## Folder Structure

```
CloudCart/
├── .github/workflows/deploy.yml   # CI/CD pipeline
├── backend/
│   ├── config/db.js               # MongoDB Atlas connection
│   ├── controllers/               # authController, userController, productController, cartController, orderController
│   ├── middleware/                # authMiddleware, errorHandler, validateRequest
│   ├── models/                    # User, Product, Cart, Order
│   ├── routes/                    # authRoutes, userRoutes, productRoutes, cartRoutes, orderRoutes
│   ├── utils/                     # generateToken, seeder
│   ├── server.js                  # Express entry point
│   └── .env.example
├── frontend/
│   ├── public/index.html
│   ├── src/
│   │   ├── components/            # Navbar, Footer, Loader, ProductCard, StarRating, Pagination
│   │   ├── context/               # AuthContext, CartContext, ThemeContext
│   │   ├── pages/                 # Home, Products, ProductDetail, Cart, Checkout, Orders, OrderDetail, Login, Register, Profile, NotFound
│   │   ├── pages/admin/           # Dashboard, AdminProducts, AdminProductForm, AdminOrders, AdminUsers
│   │   ├── services/              # api.js (Axios), index.js (all service modules)
│   │   ├── App.jsx                # Route tree with guards
│   │   └── index.css              # Tailwind layers + component classes
│   ├── tailwind.config.js
│   └── .env.example
├── .gitignore
└── README.md
```

---

## Database Models

**User:** name, email, password (bcrypt), role, phone, address, isActive

**Product:** title, description, image, category, brand, price, discountPrice, stock, sku, ratings, reviews[], isActive

**Cart:** user, items[{ product, title, image, price, quantity }], virtuals: totalItems, totalPrice

**Order:** user, items[], shippingAddress, paymentMethod, itemsPrice, shippingPrice, taxPrice, totalPrice, paymentStatus, orderStatus, timestamps

---

## API Reference

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/register | Public | Register |
| POST | /api/auth/login | Public | Login |
| POST | /api/auth/logout | Private | Logout |
| GET | /api/auth/me | Private | Current user |
| GET | /api/products | Public | List/search/filter products |
| GET | /api/products/:id | Public | Product detail |
| POST | /api/products | Admin | Create product |
| PUT | /api/products/:id | Admin | Update product |
| DELETE | /api/products/:id | Admin | Delete product |
| GET | /api/cart | Private | Get cart |
| POST | /api/cart | Private | Add to cart |
| PUT | /api/cart/:id | Private | Update quantity |
| DELETE | /api/cart/:id | Private | Remove item |
| POST | /api/orders | Private | Place order |
| GET | /api/orders/my-orders | Private | My orders |
| GET | /api/orders | Admin | All orders |
| PUT | /api/orders/:id/status | Admin | Update status |
| GET | /api/orders/stats | Admin | Dashboard stats |
| GET | /api/users | Admin | All users |
| PUT | /api/users/:id | Admin | Update user |

---

## Installation

### Prerequisites
- Node.js >= 18, npm >= 9
- MongoDB Atlas account
- AWS account (for deployment)

### Clone & Install
```bash
git clone https://github.com/Sksoham/CloudCart.git
cd CloudCart

# Backend
cd backend && npm install

# Frontend
cd ../frontend && npm install
```

---

## Environment Variables

### backend/.env
```env
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/cloudcart
JWT_SECRET=your_super_secret_min_32_chars
JWT_EXPIRES_IN=7d
JWT_COOKIE_EXPIRES_IN=7
CLIENT_URL=http://localhost:3000
ADMIN_EMAIL=admin@cloudcart.com
ADMIN_PASSWORD=your_unique_local_password
```

### frontend/.env
```env
REACT_APP_API_URL=http://localhost:5000
```

---

## Running Locally

### Docker Desktop (Windows)

Start Docker Desktop with the Linux engine enabled. From this repository's root
(the folder containing this README, `backend`, and `frontend`), run:

```powershell
.\start-docker.ps1
```

The script finds Docker Desktop even if `docker` is not on PATH, builds the app,
waits for all three services to be healthy, and adds the demo admin and 12 products
if they are absent. Existing users, orders, and products are preserved.

- Storefront: http://localhost:3000
- API health through Nginx: http://localhost:3000/api/health
- Direct API: http://localhost:5000/api/health
- Demo admin: `admin@cloudcart.com` / `Admin@1234` (unless overridden)

The optional, ignored `.env.docker` file overrides Compose's local defaults. It
supports `MONGO_ROOT_USERNAME`, `MONGO_ROOT_PASSWORD`, `JWT_SECRET`, `ADMIN_EMAIL`,
and `ADMIN_PASSWORD`. MongoDB credentials in the connection URI must be URL-safe.
These defaults are for a local demo; the published ports are bound to localhost.

If Docker is on PATH, the equivalent commands are:

```powershell
docker compose --env-file .env.docker up --build -d --wait
docker compose --env-file .env.docker exec -T backend npm run seed
docker compose ps
docker compose logs --tail 100
docker compose down
```

Omit `--env-file .env.docker` if that optional file does not exist. MongoDB data is
stored in the `cloudcart_mongo-data` volume and survives `docker compose down`.
Avoid `down -v` unless you intend to delete that data. After editing source files,
run the start script again to rebuild. Docker Desktop shows the services together
under the **cloudcart** project. If a port is already occupied, stop the app using
it before starting CloudCart.

### Without Docker

```bash
# Terminal 1 — Backend
cd backend
cp .env.example .env    # fill in real values
npm run dev             # http://localhost:5000

# Terminal 2 — Frontend
cd frontend
cp .env.example .env    # fill in real values
npm start               # http://localhost:3000
```

---

## Seeding the Database

```bash
cd backend
node utils/seeder.js           # seeds admin + 12 products
node utils/seeder.js --destroy # wipe all data
```

**Local demo only:** admin@cloudcart.com / Admin@1234 unless overridden. Demo seeding is blocked when NODE_ENV=production. Do not expose the local demo to the internet.

---

## AWS Deployment

### Frontend (S3 + CloudFront)

1. Create S3 bucket, enable static website hosting
2. Build: `REACT_APP_API_URL=https://api.your-domain.example npm run build`
3. Upload: `aws s3 sync build/ s3://your-bucket --delete`
4. Create CloudFront distribution pointing to S3
5. Add custom error page: 404 → /index.html (200) for SPA routing

### Backend (EC2)

```bash
# On EC2 (Ubuntu 22.04)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm install -g pm2

git clone https://github.com/Sksoham/CloudCart.git
cd CloudCart/backend
cp .env.example .env && nano .env  # set production values

pm2 start server.js --name cloudcart-api
pm2 startup && pm2 save
```

**EC2 Security Group:** Restrict SSH to authorized sources and serve the API via HTTPS through a reverse proxy or load balancer. Do not expose the raw application port publicly.

---

## CI/CD Pipeline

`.github/workflows/deploy.yml` validates pushes and pull requests to `main`. AWS deployment jobs are opt-in: set repository variable `ENABLE_AWS_DEPLOY=true` only after configuring the required secrets, a verified SSH host key, and a secure HTTPS API endpoint.

1. **test** — isolated marketplace integration tests using MongoDB Memory Server
2. **build** — `npm run build` (React production bundle)
3. **deploy-frontend** — `aws s3 sync` + CloudFront invalidation
4. **deploy-backend** — SSH → git pull → npm ci → pm2 reload

### Required GitHub Secrets

| Secret | Value |
|--------|-------|
| AWS_ACCESS_KEY_ID | IAM user access key |
| AWS_SECRET_ACCESS_KEY | IAM user secret |
| AWS_REGION | e.g. ap-south-1 |
| S3_BUCKET_NAME | Your S3 bucket name |
| CLOUDFRONT_DISTRIBUTION_ID | CloudFront ID |
| EC2_HOST | EC2 public IP |
| EC2_USER | ubuntu (or ec2-user) |
| EC2_SSH_KEY | Full PEM key content |
| EC2_KNOWN_HOSTS | Trusted SSH known_hosts entry obtained through a verified channel |
| REACT_APP_API_URL | https://api.your-domain.example |

---

## AWS Services Used

| Service | Purpose |
|---------|---------|
| EC2 | Node.js/Express API hosting |
| S3 | React static file hosting |
| CloudFront | CDN, HTTPS, global edge cache |
| IAM | CI/CD deployment permissions |
| MongoDB Atlas | Cloud database (non-AWS) |

---


## Future Improvements

- [ ] Stripe / Razorpay real payment integration
- [ ] AWS Lambda for serverless image resize
- [ ] AWS SES for transactional emails
- [ ] AWS ElastiCache (Redis) for session caching
- [ ] AWS CloudWatch for centralised logging
- [ ] Elasticsearch / OpenSearch for advanced search
- [ ] Multi-image product gallery (S3 pre-signed URLs)
- [ ] Wishlist feature
- [ ] Coupon / discount code system
- [ ] WebSocket real-time order notifications
- [ ] Terraform IaC for reproducible AWS setup
- [ ] Docker + ECS containerised deployment
- [ ] Full Jest + Supertest test coverage

---

## License

MIT License — see [LICENSE](LICENSE) for software terms. Third-party media may have separate terms. See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

> Built as a cloud computing internship portfolio project demonstrating full-stack development, REST API design, React architecture, AWS deployment, and DevOps automation.


## CloudCart Local marketplace demo

CloudCart now supports local sellers and in-person collection: discover a product,
reserve it online, wait for the seller to prepare it, and pay at the shop.

- `/shops`: browse public shop profiles, neighbourhoods, addresses and pickup hours.
- `/products`: search by product, area/city, shop, category, final selling price and stock.
- `/seller`: any registered customer can create a shop profile and become a seller.
  Sellers manage only their own listings and pickup orders.
- `/checkout`: one shop per basket; customer name, phone, preferred pickup date and
  optional note. No delivery charge or online payment. Listed prices are final.
- `/orders`: follow Requested -> Confirmed -> Ready for pickup -> Collected.
  The seller enters the customer's pickup code after receiving payment.
  Customers may cancel before an order is ready; sellers may cancel before collection.
  Cancellation releases reserved inventory once. Stock reservation uses conditional
  database updates to prevent selling the same last unit twice.

Start Docker Desktop, then run from this project directory in PowerShell:

```powershell
.\start-docker.ps1
```

Open http://localhost:3000. The seed is additive: it retains existing customers,
orders, edited products and stock, attaches unassigned sample products to demo shops,
and adds four everyday products. Existing delivery orders remain readable.

Demo sellers (password `Seller@1234`, unless overridden when first seeded):

| Email | Shop | Sample area |
| --- | --- | --- |
| seller@cloudcart.com | Neighbourhood Essentials | Kothrud, Pune |
| techseller@cloudcart.com | Corner Tech & Books | Shivajinagar, Pune |
| styleseller@cloudcart.com | The Local Lifestyle Store | Baner, Pune |
| electronics@cloudcart.com | Pixel Point Mobiles & Laptops | Aundh, Pune |

These shops have sample addresses and are visibly labelled Demo. They are not real
businesses. Register a customer account to demonstrate ordering. To demonstrate
both roles together, use separate normal/private browser sessions.

### Verification

```powershell
npm run build --prefix frontend
npm run test:marketplace --prefix backend
```

The integration suite creates an isolated temporary MongoDB database. It checks
onboarding, ownership/authorization, filtering, single-shop baskets, current prices,
pickup transitions and codes, cancellation, and last-unit stock contention. On this
Windows setup it can reuse the installed MongoDB 6.0.14 test binary; Docker uses
MongoDB 7. If no test binary is cached, mongodb-memory-server downloads MongoDB 7.0.14.

### Demo scope

Pickup dates are preferences, not reserved appointment slots. Order status is
refreshed in the app; SMS/email notifications and online payments are not integrated.
Location discovery uses typed area/city names rather than GPS distance. Product
photos are entered as URLs. Production work still includes verified sellers,
secure deployment credentials, and transaction/recovery handling across database
writes if a process fails during checkout or cancellation.

Pixel Point has six real-model demo listings (three phones and three laptops), each
with a sample price and a matching locally hosted catalogue photograph. Image sources
are recorded in `frontend/public/images/electronics-photo-credits.json`. These listings belong only to Pixel Point;
seeding preserves existing Corner Tech & Books products and all other shop records.
