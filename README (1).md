# Pelikula REST API

A RESTful API for managing Pelikula movie data. The application is built with **Node.js**, **Express 5**, **Firebase Authentication**, and **Cloud Firestore**.

It provides endpoints for authentication and for managing movies, genres, directors, actors, movie-actor relationships, and reviews.

## Features

- Firebase Authentication registration, login, and ID-token refresh.
- Public read operations (`GET`) for all resource collections.
- Firebase Bearer-token authentication for create, update, and delete operations.
- CRUD operations using `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.
- Bulk record creation for supported resources.
- Firestore-backed storage.
- Generated readable IDs for records:
  - Movies: `MOV-###`
  - Genres: `GEN-###`
  - Directors: `DIR-###`
  - Actors: `ACT-###`
  - Movie actors: `MAC-###`
  - Reviews: `REV-###`

## Technology stack

- Node.js (CommonJS)
- Express.js 5
- Firebase Admin SDK
- Firebase Authentication
- Cloud Firestore
- Postman (for API testing)

## Project structure

```text
dana-sia-final/
├── configuration/
│   ├── firebaseConfig.js
│   └── loadEnv.js
├── controllers/
│   ├── actorController.js
│   ├── authController.js
│   ├── directorController.js
│   ├── genreController.js
│   ├── movieActorController.js
│   ├── movieController.js
│   └── reviewController.js
├── credentials/
│   └── serviceAccountKey.json   # Supply this securely; do not commit it
├── middleware/
│   └── verifyFirebaseToken.js
├── routes/
│   ├── actorRoutes.js
│   ├── authRoutes.js
│   ├── directorRoutes.js
│   ├── genreRoutes.js
│   ├── movieActorRoutes.js
│   ├── movieRoutes.js
│   └── reviewRoutes.js
├── services/
│   ├── movieIdGenerator.js
│   └── sharedIdGenerator.js
├── .env                         # Supply locally; do not commit it
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## Requirements

Install the following before running the project:

- Node.js and npm
- A Firebase project
- Cloud Firestore enabled in that Firebase project
- A Firebase service-account credential JSON file
- A Firebase Web API key for the Authentication endpoints

## Setup

### 1. Get the project files

Clone the repository or extract the project ZIP, then open a terminal in the project directory.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Firebase Admin credentials

Create the following file:

```text
credentials/serviceAccountKey.json
```

Place your Firebase service-account JSON credentials in that file. The API loads this file in `configuration/firebaseConfig.js` to initialize Firebase Admin and connect to Firestore.

**Security:** Never commit the service-account JSON file, publish it, or include its contents in screenshots or demonstrations. If a real credential has been exposed, revoke or rotate it in Firebase/Google Cloud.

### 4. Configure the environment variable

Create a `.env` file in the project root:

```env
FIREBASE_WEB_API_KEY=your_firebase_web_api_key
```

The API uses this key for Firebase Authentication registration, login, and token refresh. Do not commit `.env` or share its value.

### 5. Start the API

```bash
npm start
```

The server listens on:

```text
http://localhost:3000
```

The port is currently set to `3000` in `server.js`.

### 6. Check the server

Send a `GET` request to:

```http
GET http://localhost:3000/
```

A successful response looks like:

```json
{
  "message": "Pelikula REST API is operational.",
  "status": "operational"
}
```

## Authentication

The authentication endpoints are public and do not require an Authorization header.

| Method | Endpoint | Purpose | Success status |
|---|---|---|---:|
| POST | `/api/auth/register` | Create a Firebase Authentication account | `201 Created` |
| POST | `/api/auth/login` | Sign in and obtain tokens | `200 OK` |
| POST | `/api/auth/refresh` | Exchange a refresh token for a new ID token | `200 OK` |

### Register

```http
POST http://localhost:3000/api/auth/register
Content-Type: application/json
```

```json
{
  "email": "user@example.com",
  "password": "your-test-password"
}
```

A successful response includes the user's UID, email, ID token, refresh token, and token expiration information.

### Login

```http
POST http://localhost:3000/api/auth/login
Content-Type: application/json
```

```json
{
  "email": "user@example.com",
  "password": "your-test-password"
}
```

Copy the returned `idToken` (also returned as `token`) for authenticated requests.

### Refresh token

```http
POST http://localhost:3000/api/auth/refresh
Content-Type: application/json
```

```json
{
  "refreshToken": "YOUR_FIREBASE_REFRESH_TOKEN"
}
```

The response contains a renewed ID token and refresh token.

## Authorization

All resource `GET` routes are public. All resource mutations require a valid Firebase ID token:

- `POST`
- `PUT`
- `PATCH`
- `DELETE`

In Postman, select **Authorization → Bearer Token** and paste the ID token returned by the login or refresh endpoint.

Alternatively, add this header:

```http
Authorization: Bearer YOUR_FIREBASE_ID_TOKEN
Content-Type: application/json
```

Do not use the refresh token as the Bearer token. Protected endpoints expect a Firebase **ID token**.

## API endpoints

Set the base URL to:

```text
http://localhost:3000
```

For `:id` routes, replace `:id` with the actual document ID, for example `MOV-001`.

### Movies

| Method | Endpoint | Description | Success status |
|---|---|---|---:|
| GET | `/api/movies` | Get all movies | `200 OK` |
| GET | `/api/movies/:id` | Get a movie by ID | `200 OK` |
| POST | `/api/movies` | Create a movie | `201 Created` |
| POST | `/api/movies/bulk` | Create multiple movies | `201 Created` |
| PUT | `/api/movies/:id` | Replace a movie record | `200 OK` |
| PATCH | `/api/movies/:id` | Update selected movie fields | `200 OK` |
| DELETE | `/api/movies/:id` | Delete a movie | `200 OK` |

### Genres

| Method | Endpoint | Description | Success status |
|---|---|---|---:|
| GET | `/api/genres` | Get all genres | `200 OK` |
| GET | `/api/genres/:id` | Get a genre by ID | `200 OK` |
| POST | `/api/genres` | Create a genre | `201 Created` |
| POST | `/api/genres/bulk` | Create multiple genres | `201 Created` |
| PUT | `/api/genres/:id` | Replace a genre record | `200 OK` |
| PATCH | `/api/genres/:id` | Update selected genre fields | `200 OK` |
| DELETE | `/api/genres/:id` | Delete a genre | `200 OK` |

### Directors

| Method | Endpoint | Description | Success status |
|---|---|---|---:|
| GET | `/api/directors` | Get all directors | `200 OK` |
| GET | `/api/directors/:id` | Get a director by ID | `200 OK` |
| POST | `/api/directors` | Create a director | `201 Created` |
| POST | `/api/directors/bulk` | Create multiple directors | `201 Created` |
| PUT | `/api/directors/:id` | Replace a director record | `200 OK` |
| PATCH | `/api/directors/:id` | Update selected director fields | `200 OK` |
| DELETE | `/api/directors/:id` | Delete a director | `200 OK` |

### Actors

| Method | Endpoint | Description | Success status |
|---|---|---|---:|
| GET | `/api/actors` | Get all actors | `200 OK` |
| GET | `/api/actors/:id` | Get an actor by ID | `200 OK` |
| POST | `/api/actors` | Create an actor | `201 Created` |
| POST | `/api/actors/bulk` | Create multiple actors | `201 Created` |
| PUT | `/api/actors/:id` | Replace an actor record | `200 OK` |
| PATCH | `/api/actors/:id` | Update selected actor fields | `200 OK` |
| DELETE | `/api/actors/:id` | Delete an actor | `200 OK` |

### Movie actors

| Method | Endpoint | Description | Success status |
|---|---|---|---:|
| GET | `/api/movieActors` | Get all movie-actor relationships | `200 OK` |
| GET | `/api/movieActors/:id` | Get a relationship by ID | `200 OK` |
| POST | `/api/movieActors` | Create a relationship | `201 Created` |
| POST | `/api/movieActors/bulk` | Create multiple relationships | `201 Created` |
| PUT | `/api/movieActors/:id` | Replace a relationship | `200 OK` |
| PATCH | `/api/movieActors/:id` | Update selected relationship fields | `200 OK` |
| DELETE | `/api/movieActors/:id` | Delete a relationship | `200 OK` |

### Reviews

| Method | Endpoint | Description | Success status |
|---|---|---|---:|
| GET | `/api/reviews` | Get all reviews | `200 OK` |
| GET | `/api/reviews/:id` | Get a review by ID | `200 OK` |
| POST | `/api/reviews` | Create a review | `201 Created` |
| POST | `/api/reviews/bulk` | Create multiple reviews | `201 Created` |
| PUT | `/api/reviews/:id` | Replace a review | `200 OK` |
| PATCH | `/api/reviews/:id` | Update selected review fields | `200 OK` |
| DELETE | `/api/reviews/:id` | Delete a review | `200 OK` |

## Query parameters and path parameters

### Current query-parameter support

The current route and controller implementation does **not** read `req.query` or define query-string filters, search terms, sorting, or pagination. Therefore, the collection `GET` endpoints currently return the records without query-parameter filtering.

For example, this is a valid current request:

```http
GET http://localhost:3000/api/movies
```

The following are **not implemented as API features** in the current source code and should not be expected to filter or paginate results:

```http
GET /api/movies?genre=action
GET /api/movies?search=batman
GET /api/movies?page=1&limit=10
GET /api/movies?sortBy=title&order=asc
```

They may still be accepted by Express as URLs, but the current controllers ignore those query-string values.

### Path parameter: `:id`

The individual-record routes use a path parameter named `id`. Replace `:id` with the actual generated document ID:

```http
GET http://localhost:3000/api/movies/MOV-001
```

The same `:id` pattern is used for individual genres, directors, actors, movie-actor relationships, and reviews. This is a **path parameter**, not a query parameter.

### Query parameters versus path parameters

| Parameter type | Example | Purpose in this API |
|---|---|---|
| Path parameter | `/api/movies/MOV-001` | Identifies one specific record; implemented |
| Query parameter | `/api/movies?genre=action` | Would filter a collection; not currently implemented |

If filtering, searching, sorting, or pagination is required, the controllers and their validation logic must be extended to read and process `req.query` before documenting those parameters as supported.

## Request method guide

- **GET** retrieves a collection or a single record. No Bearer token is required by the resource routes.
- **POST** creates a new record. A valid Bearer token is required.
- **POST `/bulk`** creates multiple records in one request. A valid Bearer token is required.
- **PUT** replaces a record and requires the complete set of fields accepted by that resource. A valid Bearer token is required.
- **PATCH** updates only the supplied accepted fields. A valid Bearer token is required.
- **DELETE** removes a record. A valid Bearer token is required.

The controllers validate request fields. Check the relevant controller file for the exact accepted fields and required values for each resource before preparing request bodies.

### Bulk request format

The bulk endpoints accept arrays and can create up to 450 records per request.

For genres, directors, actors, movie actors, and reviews, the request body uses a `records` array:

```json
{
  "records": [
    {
      "exampleField": "Example value"
    },
    {
      "exampleField": "Another value"
    }
  ]
}
```

For movies, the bulk endpoint accepts either a `movies` array or a `records` array:

```json
{
  "movies": [
    {
      "exampleField": "Example value"
    }
  ]
}
```

The example fields above are placeholders. Use the exact field names and required values defined in each resource controller.

## Response codes and error handling

The API uses the following response codes in its implemented routes:

| Status | Meaning | Typical situation |
|---:|---|---|
| `200 OK` | Request succeeded | Read, update, patch, or delete completed |
| `201 Created` | Resource created | Successful registration or record creation |
| `400 Bad Request` | Invalid input | Missing required fields, invalid body, or invalid fields |
| `401 Unauthorized` | Authentication failed | Missing, invalid, or expired Firebase ID token; invalid login credentials |
| `404 Not Found` | Record not found | Requested resource ID does not exist |
| `409 Conflict` | Conflict | Registration email already exists |
| `500 Internal Server Error` | Server-side failure | Unexpected server, Firebase, or configuration error |

For protected resource mutations, a missing or invalid Firebase ID token returns `401 Unauthorized`.

## Testing with Postman

1. Start the API with `npm start`.
2. Send `GET http://localhost:3000/` to confirm that the server is operational.
3. Register a test account using `POST /api/auth/register`, or sign in using `POST /api/auth/login`.
4. Copy the returned Firebase ID token.
5. Test public `GET` endpoints.
6. For each `POST`, `PUT`, `PATCH`, and `DELETE` request, set Authorization to **Bearer Token** and provide the ID token.
7. Use valid JSON request bodies for create and update requests.
8. Record the response status code and response body for each request.
9. Test error cases, including missing/invalid tokens, invalid request bodies, and nonexistent record IDs.
10. Save screenshots showing the request method, URL, headers, request body (when applicable), response status, and response body.

### Suggested Postman collection folders

```text
Pelikula REST API
├── 01 - Server Check
├── 02 - Authentication
├── 03 - Movies
├── 04 - Genres
├── 05 - Directors
├── 06 - Actors
├── 07 - Movie Actors
├── 08 - Reviews
└── 09 - Authorization and Error Handling
```

## Notes and limitations

- The server port is hard-coded to `3000` in `server.js`.
- Firestore is initialized using the service-account file at `credentials/serviceAccountKey.json`.
- Authentication endpoints require `FIREBASE_WEB_API_KEY` in `.env`.
- Resource reads are public; resource mutations require Firebase ID-token verification.
- Bulk creation is limited to 450 records per request.
- The `npm test` script is currently a placeholder and does not run an automated test suite. Use Postman or add a test framework and test cases if automated testing is required.
- Expected success codes in this README are based on the route/controller implementation. Always record actual responses from your running environment when preparing test evidence.

## Security

- Keep `.env` and `credentials/serviceAccountKey.json` private.
- Never commit API keys, Firebase tokens, passwords, or service-account credentials.
- Use a dedicated test Firebase project/account for demonstrations where possible.
- Do not include real credentials or tokens in Postman screenshots, exported collections, or documentation.

## License

The `package.json` currently declares the project license as `ISC`. Confirm the intended project licensing before distributing the code.
