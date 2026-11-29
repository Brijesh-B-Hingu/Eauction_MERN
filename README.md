# PrimeBid – MERN Auction Platform

PrimeBid is a full-stack online auction application built with the **MERN stack (MongoDB, Express.js, React.js, and Node.js)**. It provides separate workflows for auctioneers, bidders, and administrators. Auctioneers can publish items with scheduled start and end times, bidders can place bids during an active auction, and administrators can manage listings and review platform commission payment proofs.

The project includes a React-based user interface, a REST API, MongoDB data models, cloud image storage, email notifications, and scheduled backend tasks for auction closing and commission settlement.

---

## Table of Contents

- [Features](#features)
- [User Roles](#user-roles)
- [Auction and Commission Workflow](#auction-and-commission-workflow)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [API Routes](#api-routes)
- [Important Implementation Notes](#important-implementation-notes)
- [Future Improvements](#future-improvements)

---

## Features

### 1. Account Registration and Authentication

- Account registration with username, email, phone number, address, password, role, and profile image.
- Two account types are available through the registration interface: **Auctioneer** and **Bidder**.
- Auctioneer registration also collects payment details used when communicating with auction winners:
  - Bank transfer details
  - Easypaisa account number
  - PayPal email address
- Passwords are hashed using `bcrypt` before being stored.
- JWT-based authentication is used to identify logged-in users.
- Authentication tokens are returned in an HTTP-only cookie, and protected API routes check the logged-in user's role.
- Users can log out and view their profile information.

### 2. Auction Listing and Discovery

- Browse auction listings from the Auctions section.
- View featured and upcoming auction sections on the home page.
- Open an individual auction to view its description, image, category, item condition, starting bid, current bid, schedule, and bidder information.
- View the auctions created by the logged-in auctioneer.
- Auction images are uploaded to **Cloudinary** and their URLs are stored with the auction record.

### 3. Auction Creation and Management

Auctioneers can create an auction by providing:

- Item title and description
- Category and condition (`New` or `Used`)
- Starting bid amount
- Auction start date and time
- Auction end date and time
- Item image

The backend validates the required fields and checks that the start time is in the future and earlier than the end time. The current implementation also limits an auctioneer to one auction whose end time has not yet passed.

Auctioneers can view their listings, delete a listing through the interface, and republish an ended auction by selecting a new schedule. Republishing resets its bid history and current bid.

### 4. Bidding System

- Registered users with the **Bidder** role can place bids on active auctions.
- A bid can only be placed after an auction has started and before it has ended.
- The bid amount must be higher than both the current bid and the starting bid.
- Auction details include bid information and a list of bidders ordered by bid amount.
- The highest bid is used when the auction closes to identify the winner.

### 5. Auction Closing and Winner Notification

A scheduled backend task checks for auctions whose end time has passed and whose commission has not yet been calculated. When an auction is processed, the application:

1. Calculates the platform commission as **5% of the auction's current bid**.
2. Identifies the highest bidder when a qualifying bid exists.
3. Updates the winner's auction statistics and total bid expenditure.
4. Adds the commission amount to the auctioneer's unpaid commission balance.
5. Sends the winner an email containing the auction result and the auctioneer's available payment details.
6. Marks the auction's commission calculation as processed to avoid processing the same auction repeatedly.

The scheduled task is configured to run once every minute.

### 6. Commission Payment Proof Submission

- Auctioneers can view the commission submission page and upload a payment proof image.
- The submission includes the amount and a comment.
- The backend checks that the submitted amount does not exceed the auctioneer's unpaid commission balance.
- Payment proof images are uploaded to Cloudinary.
- Each submission is stored with a status. The available statuses are `Pending`, `Approved`, `Rejected`, and `Settled`.
- Auctioneers with an unpaid commission balance are prevented from creating another auction until the balance is addressed.

### 7. Super Admin Dashboard

The dashboard is restricted to users with the **Super Admin** role and includes:

- Monthly commission revenue chart.
- Monthly registration statistics for bidders and auctioneers.
- A list of submitted commission payment proofs.
- Payment proof detail view, including the uploaded proof image and comment.
- Ability to update the submitted amount and payment proof status.
- Ability to delete a payment proof.
- Ability to remove an auction listing.

When a proof is marked as approved, a scheduled backend task processes the approved proof, updates the auctioneer's unpaid commission balance, records the commission payment, marks the proof as settled, and sends a confirmation email. This task also runs once every minute.

### 8. Bidder Leaderboard

The leaderboard displays bidder rankings using recorded bid expenditure and includes each listed bidder's profile image, username, expenditure, and number of auctions won. The page displays up to the first 100 entries returned by the backend.

### 9. Informational and Contact Pages

The frontend also contains:

- Home page with featured auctions, upcoming auctions, and leaderboard previews.
- How It Works page.
- About Us page.
- Contact Us form integrated with EmailJS.
- Responsive navigation drawer with role-based menu links.
- Loading indicators and toast notifications for user feedback.

---

## User Roles

| Role | Main capabilities |
|---|---|
| **Visitor** | View public auction listings, home page content, leaderboard, and informational pages; register or log in. |
| **Auctioneer** | Create and manage auction listings, view own auctions, republish ended auctions, provide payment details, and submit commission payment proofs. |
| **Bidder** | Browse auction items, view auction details, place bids on active auctions, and appear on the bidder leaderboard. |
| **Super Admin** | Access the admin dashboard, review commission proofs, update proof statuses, view monthly charts, and delete auction listings. |

> **Note:** The public registration form offers Auctioneer and Bidder roles only. There is no default Super Admin account or admin-registration flow included in the project. A Super Admin account must be provisioned separately through a controlled database/seed process.

---

## Auction and Commission Workflow

```text
Auctioneer registers
        |
        v
Creates an auction with an item image and schedule
        |
        v
Auction appears in the auction listings
        |
        v
Bidders place valid bids while the auction is active
        |
        v
Auction end time passes
        |
        v
Scheduled task identifies the highest bidder
        |
        +----> Winner receives an email with payment instructions
        |
        v
Platform commission (5% of current bid) is added
        to the auctioneer's unpaid commission balance
        |
        v
Auctioneer uploads commission payment proof
        |
        v
Super Admin reviews and updates the proof status
        |
        v
Approved proof is processed by the scheduled task
        |
        v
Commission record is created and the balance is updated
```

---

## Technology Stack

### Frontend

- **React 18** – Component-based user interface.
- **Vite 5** – Frontend development server and production build tool.
- **React Router** – Client-side page navigation.
- **Redux Toolkit** – Global state management for users, auctions, bids, commissions, and admin data.
- **Axios** – HTTP requests to the backend API.
- **Tailwind CSS** – Utility-first styling.
- **Chart.js / react-chartjs-2** – Dashboard charts.
- **React Toastify** – Toast notifications.
- **Lucide React, React Icons** – Interface icons.
- **EmailJS Browser SDK** – Contact form email submission.

### Backend

- **Node.js** – JavaScript runtime.
- **Express.js** – REST API and middleware.
- **MongoDB** – Application database.
- **Mongoose** – MongoDB object modelling.
- **JSON Web Token (JWT)** – Authentication.
- **bcrypt** – Password hashing.
- **Cloudinary** – Profile, auction, and payment-proof image storage.
- **express-fileupload** – Incoming file handling for profile, auction, and payment-proof images.
- **node-cron** – Scheduled auction closing and commission verification tasks.
- **Nodemailer** – Email notifications through SMTP.
- **cookie-parser / cors / dotenv** – Cookie handling, cross-origin configuration, and environment variables.

---

## Project Structure

```text
 eAuction/
 ├── backend/
 │   ├── automation/
 │   │   ├── endedAuctionCron.js
 │   │   └── verifyCommissionCron.js
 │   ├── config/
 │   │   └── config.env
 │   ├── controllers/
 │   │   ├── auctionItemController.js
 │   │   ├── bidController.js
 │   │   ├── commissionController.js
 │   │   ├── superAdminController.js
 │   │   └── userController.js
 │   ├── database/
 │   │   └── connection.js
 │   ├── middlewares/
 │   │   ├── auth.js
 │   │   ├── catchAsyncErrors.js
 │   │   ├── checkAuctionEndTime.js
 │   │   ├── error.js
 │   │   └── trackCommissionStatus.js
 │   ├── models/
 │   │   ├── auctionSchema.js
 │   │   ├── bidSchema.js
 │   │   ├── commissionProofSchema.js
 │   │   ├── commissionSchema.js
 │   │   └── userSchema.js
 │   ├── router/
 │   │   ├── auctionItemRoutes.js
 │   │   ├── bidRoutes.js
 │   │   ├── commissionRouter.js
 │   │   ├── superAdminRoutes.js
 │   │   └── userRoutes.js
 │   ├── utils/
 │   │   ├── jwtToken.js
 │   │   └── sendEmail.js
 │   ├── app.js
 │   ├── package.json
 │   └── server.js
 │
 └── frontend/
     ├── public/
     ├── src/
     │   ├── assets/
     │   ├── custom-components/
     │   ├── layout/
     │   ├── pages/
     │   │   ├── Dashboard/
     │   │   ├── home-sub-components/
     │   │   ├── About.jsx
     │   │   ├── AuctionItem.jsx
     │   │   ├── Auctions.jsx
     │   │   ├── Contact.jsx
     │   │   ├── CreateAuction.jsx
     │   │   ├── Home.jsx
     │   │   ├── Leaderboard.jsx
     │   │   ├── Login.jsx
     │   │   ├── SignUp.jsx
     │   │   ├── SubmitCommission.jsx
     │   │   ├── UserProfile.jsx
     │   │   ├── ViewAuctionDetails.jsx
     │   │   └── ViewMyAuctions.jsx
     │   ├── store/
     │   │   ├── slices/
     │   │   └── store.js
     │   ├── App.jsx
     │   ├── App.css
     │   └── index.css
     ├── index.html
     ├── package.json
     ├── package-lock.json
     ├── tailwind.config.js
     └── vite.config.js
```

---

## Prerequisites

Install the following before running the project:

- **Node.js 18 or later** and npm.
- **MongoDB** database, either a local MongoDB instance or a MongoDB Atlas cluster.
- **Cloudinary** account for image uploads.
- SMTP credentials for sending backend notification emails.

The frontend currently sends API requests to `http://localhost:5000`. The backend should therefore run on port `5000` for the default local setup unless the frontend API URLs are updated.

---

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd eAuction
```

### 2. Configure the backend

Open a terminal in the backend directory:

```bash
cd backend
npm install
```

Create or update the configuration file at:

```text
backend/config/config.env
```

Add the environment variables shown in the next section. Use your own credentials; do not commit real secrets to GitHub.

### 3. Configure the frontend

Open another terminal from the project root:

```bash
cd frontend
npm install
```

No frontend `.env` file is currently used for the API URL. The API base address is hard-coded in the Redux async actions as `http://localhost:5000/api/v1`.

---

## Environment Configuration

The backend loads its configuration from `backend/config/config.env` using `dotenv`. Add the following keys in `KEY=value` format:

```env
# Server
PORT=5000
FRONTEND_URL=http://localhost:5173

# MongoDB
MONGO_URI=mongodb://127.0.0.1:27017

# JWT and cookie settings
JWT_SECRET_KEY=replace_with_a_long_random_secret
JWT_EXPIRE=7d
COOKIE_EXPIRE=7

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# SMTP / Nodemailer
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_SERVICE=your_email_service
SMTP_MAIL=your_email@example.com
SMTP_PASSWORD=your_email_app_password
```

### Environment variable descriptions

| Variable | Purpose |
|---|---|
| `PORT` | Port used by the Express server. The frontend currently expects `5000`. |
| `FRONTEND_URL` | Frontend origin allowed by the backend CORS configuration. For the default Vite server, use `http://localhost:5173`. |
| `MONGO_URI` | MongoDB connection URI. The application uses the database name `MERN_AUCTION_PLATFORM`. |
| `JWT_SECRET_KEY` | Secret used to sign and verify authentication tokens. |
| `JWT_EXPIRE` | JWT expiration setting, for example `7d`. |
| `COOKIE_EXPIRE` | Cookie lifetime in days. |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name. |
| `CLOUDINARY_API_KEY` | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret. |
| `SMTP_HOST` | SMTP server host. |
| `SMTP_PORT` | SMTP server port. |
| `SMTP_SERVICE` | Nodemailer service name, when using a named email provider. |
| `SMTP_MAIL` | SMTP account email address used as the sender. |
| `SMTP_PASSWORD` | SMTP password or provider-generated app password. |

> **MongoDB Atlas:** If you use Atlas, set `MONGO_URI` to your Atlas connection string instead of the local URI shown above. Keep credentials out of source control.

> **Email setup:** Backend emails are sent through Nodemailer. Auction-winner and commission-settlement notifications will not work until valid SMTP settings are provided.

> **Image upload setup:** Registration, auction creation, and commission-proof submission use Cloudinary. Configure all three Cloudinary variables before testing those flows.

---

## Running the Application

Run the backend and frontend in two separate terminals.

### Terminal 1 – Backend

```bash
cd backend
npm start
```

The Express API will start on the port specified by `PORT` (use `5000` for the current frontend configuration).

The backend package also contains a `dev` script using `nodemon`. `nodemon` is not listed as a backend dependency in the supplied `package.json`; to use that script, install it first:

```bash
npm install --save-dev nodemon
npm run dev
```

### Terminal 2 – Frontend

```bash
cd frontend
npm run dev
```

Vite normally serves the frontend at:

```text
http://localhost:5173
```

Open that address in your browser. Make sure `FRONTEND_URL` in the backend configuration matches the actual frontend origin.

### Create a production frontend build

```bash
cd frontend
npm run build
```

To preview the generated build locally:

```bash
npm run preview
```

---

## API Routes

All API routes use the `/api/v1` prefix.

### User – `/api/v1/user`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/register` | Register a new Auctioneer or Bidder account. | Public |
| `POST` | `/login` | Log in to an account. | Public |
| `GET` | `/me` | Retrieve the authenticated user's profile. | Authenticated |
| `GET` | `/logout` | Log out the current user. | Authenticated |
| `GET` | `/leaderboard` | Retrieve bidder leaderboard data. | Public |

### Auction Items – `/api/v1/auctionitem`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/create` | Create an auction listing. | Auctioneer |
| `GET` | `/allitems` | Retrieve all auction listings. | Public |
| `GET` | `/auction/:id` | Retrieve auction details and bidder information. | Authenticated |
| `GET` | `/myitems` | Retrieve the logged-in auctioneer's listings. | Auctioneer |
| `DELETE` | `/delete/:id` | Delete an auction listing. | Auctioneer |
| `PUT` | `/item/republish/:id` | Republish an ended auction with a new schedule. | Auctioneer |

### Bidding – `/api/v1/bid`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/place/:id` | Place a bid on an active auction. | Bidder |

### Commission – `/api/v1/commission`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/proof` | Upload commission payment proof. | Auctioneer |

### Super Admin – `/api/v1/superadmin`

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `DELETE` | `/auctionitem/delete/:id` | Delete an auction listing from the admin dashboard. | Super Admin |
| `GET` | `/paymentproofs/getall` | Retrieve all commission payment proofs. | Super Admin |
| `GET` | `/paymentproof/:id` | Retrieve one payment proof. | Super Admin |
| `PUT` | `/paymentproof/status/update/:id` | Update a proof's status and amount. | Super Admin |
| `DELETE` | `/paymentproof/delete/:id` | Delete a payment proof. | Super Admin |
| `GET` | `/users/getall` | Retrieve monthly bidder and auctioneer registration statistics. | Super Admin |
| `GET` | `/monthlyincome` | Retrieve monthly commission revenue data. | Super Admin |

Protected routes require the authentication cookie and the required user role.

---

## Important Implementation Notes

- **No integrated payment gateway is included.** The project stores auctioneer payment details and sends them to the winner by email. Commission payment is handled by uploading proof for admin review; the application does not directly charge a bank account, PayPal account, or wallet.
- **Bidding is API-based, not WebSocket-based.** The supplied code does not include Socket.IO or another push-based real-time bidding layer. The auction detail data is fetched from the backend when the page loads and after a bid is submitted.
- **Frontend API URL is fixed in source.** Update the `http://localhost:5000/api/v1` URLs in `frontend/src/store/slices/` if you deploy the backend to another host or port.
- **CORS must match the frontend origin.** Update `FRONTEND_URL` when the frontend is hosted at a different domain or port.
- **Super Admin provisioning is manual.** The registration screen does not expose this role and the repository does not provide a default admin account or seed script.
- **Contact form configuration:** EmailJS service, template, and public-key values are currently specified in `frontend/src/pages/Contact.jsx`. Replace them with your own EmailJS project values before using the contact form in your own deployment.
- **Review authorization before production.** In particular, add server-side ownership checks to auctioneer listing-management operations so an auctioneer can only delete or republish auctions that belong to that account. Client-side page restrictions alone are not sufficient authorization.
- **Protect configuration and user data.** Use strong JWT secrets, keep Cloudinary and SMTP credentials private, restrict CORS to trusted origins, and avoid exposing database credentials in commits or screenshots.
- **Prepare the repository before pushing.** Do not commit `node_modules`, generated build output, `.DS_Store`, or local configuration files. Add suitable entries to the root `.gitignore`, and review any existing Git history before publishing. The supplied `backend/config/config.env` contains variable names only; replace it with the configured `KEY=value` entries above for local development.

---

## Future Improvements

Possible areas to extend the project include:

- WebSocket-based live bid updates and countdown synchronization.
- Integrated payment gateway support and automated transaction confirmation.
- Search, category filters, sorting, and pagination for auction listings.
- Email verification, password reset, and stronger account recovery flows.
- More granular admin and auction ownership permissions.
- Automated backend tests for authentication, auction lifecycle, bidding, and commission processing.
- Centralized frontend API configuration using environment variables.
- Deployment configuration for the frontend, backend, database, and scheduled jobs.

---

## License

No explicit project license is declared in the supplied package metadata. Add a `LICENSE` file and update this section before distributing or reusing the project publicly.
