# Event Hive: API

> REST API for Event Hive, an inter-college event management platform: colleges, organisers, events, participants, tasks and payments.

**Status:** Completed (2023) · **Stack:** Node.js, Express, MongoDB, Passport, Stripe
**Frontend:** [eventhive-client](https://github.com/prashant-software-developer/eventhive-client)

## About

Event Hive lets colleges publish events, organisers manage them, and students discover and join events across colleges. This server handles accounts (email and password, or Google and GitHub sign-in), the core records (colleges, categories, events, organisers, participants, resources, subscribers), each user's task list, and event payments through Stripe.

## API

| Area | Routes |
|---|---|
| Auth | `POST /signup`, `POST /signin`, `POST /logout`; Google and GitHub OAuth via Passport |
| Events | CRUD on `/:eventId`, `POST /:eventId/payments` (Stripe) |
| Colleges, categories, organisers, participants, resources, subscribers | full CRUD on `/` and `/:id` |
| Tasks | `GET /user/tasks/`, `POST /user/tasks/save`, `/update`, `/delete` |
| Users | profile and account routes |

## Tech stack

| Layer | Tools |
|---|---|
| Runtime | Node.js, Express |
| Database | MongoDB with Mongoose (`seeder.js` loads sample colleges) |
| Auth | JWT, sessions, Passport (local, Google, GitHub) |
| Payments | Stripe |
| Media and email | Cloudinary, Nodemailer |

## Getting started

```bash
git clone https://github.com/prashant-software-developer/eventhive-server.git
cd eventhive-server
npm install
cp .env.example .env   # then fill in the values
npm start              # nodemon index.js, default port 3000
```

### Environment variables

| Variable | Used for |
|---|---|
| `PORT` | port (defaults to 3000) |
| `MONGODB_URI` | MongoDB connection string |
| `CLIENT_URL` | allowed origin for CORS and OAuth redirects |
| `JWT_SECRET_KEY`, `SESSION_SECRET` | token and session signing |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |
| `GOOGLE_EMAIL`, `GOOGLE_PASSWORD` | the mailbox Nodemailer sends from (use an app password) |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | image uploads |
| `STRIPE_SECRET_KEY` | event payments |

## Project structure

```text
config/        database, Cloudinary, Passport strategies
controllers/   auth, category, college, event, organizer, participant, resource, subscriber, task, user
middleware/    auth tokens, error and not-found handlers
models/        one Mongoose model per resource
routes/        one router per resource
seeder.js      loads colleges.js into the database
```

## License

MIT, see [LICENSE](LICENSE).

---

<sub>Built by [Prashant Kumar Singh](https://prashantworks.com) · [GitHub](https://github.com/prashant-software-developer) · [LinkedIn](https://www.linkedin.com/in/prashant-product-engineer)</sub>
