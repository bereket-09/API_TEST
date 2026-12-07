# API_TEST: Firestore CRUD API for a health app

**A small Express + Firebase Admin API that stores health organisations and their professionals in Cloud Firestore, with a basic phone-number signup, login and OTP check.**

It was built as the backend prototype for a health app, so treat it as a learning project rather than production code (passwords are stored as plain text and OTPs are not sent anywhere).

## What it does

- **Organisations**: create, update and delete an organisation document in the `Health_App` collection.
- **Professionals**: full CRUD on a `professionals` sub-collection under each organisation, with required-field validation (first name, last name, email, phone).
- **Users**: signup stores a phone number, password and generated OTP in a `users` collection; login and OTP check read it back.

## Endpoints

Served by `index.js` on port `3000`.

| Method | Path | Description |
|---|---|---|
| `POST` | `/Health_App` | Create an organisation (`id` required; `prefix`, `address`, `organizationName`, `phone`, `userId`) |
| `PUT` | `/Health_App/:id` | Update an organisation's fields |
| `DELETE` | `/Health_App/:id` | Delete an organisation document |
| `POST` | `/Health_App/:id/professionals` | Add a professional (`firstName`, `lastName`, `email`, `phone` required) |
| `GET` | `/Health_App/:id/professionals` | List professionals, returns `{ totalCount, professionals }` |
| `GET` | `/Health_App/:id/professionals/:professional_ID` | Get one professional |
| `PUT` | `/Health_App/:id/professionals/:professional_ID` | Update a professional |
| `DELETE` | `/Health_App/:id/professionals/:professional_ID` | Delete a professional |
| `POST` | `/signup` | `{ phone_number, password }`: store the user with a generated OTP, then redirect to `/otp` |
| `POST` | `/login` | `{ phone_number, password }`: returns the user on a match |
| `GET` | `/otp?phone_number=…&otp=…` | Check an OTP |

## Tech stack

Node.js, Express 4, `firebase-admin` (Cloud Firestore), nodemon for development.

## Run it locally

1. Create a Firebase project with Firestore enabled.
2. Download a service-account key (Project settings → Service accounts → Generate new private key), save it as `ServiceAccountKey.json` in the repo root, and keep it out of git (it is in `.gitignore`).
3. Install and start:

```bash
npm install
npm run dev        # nodemon index.js, http://localhost:3000
```

No environment variables are used; the key file path and port are set in the code.

## Project layout

```
index.js       the API that runs (organisations, professionals, signup/login/OTP)
app.js         unfinished refactor of index.js that also adds an organizations sub-collection; not wired up and not runnable as is
package.json   dependencies and the dev script
```
