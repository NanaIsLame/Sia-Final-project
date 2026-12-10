# Pelikula REST API Guide

A simple guide for using the Pelikula backend with Postman.

## 1. What does the API do?

The Pelikula API lets the website send information to and get information from the database.

It works with these six types of data:

- **Movies** – movie information
- **Genres** – movie categories, such as Action or Comedy
- **Directors** – movie directors
- **Actors** – real-life actors
- **MovieActors** – connects an actor to a movie and stores the character's name
- **Reviews** – comments and ratings about movies

The database used by the project is **Cloud Firestore**.

## 2. Start the backend

Open a terminal in the backend project folder and run:

```bash
npm install
npm start
```

The API runs at:

```text
http://localhost:3000
```

Most API links start with:

```text
http://localhost:3000/api
```

For example, to view movies, use:

```text
http://localhost:3000/api/movies
```

## 3. Understand the request methods

An API request is an instruction sent to the backend.

| Method | What it means | Example |
|---|---|---|
| GET | View information | View all movies |
| POST | Add new information | Add a movie |
| PUT | Replace all information in a record | Replace a movie's details |
| PATCH | Change only some information | Change a movie's rating |
| DELETE | Remove information | Delete a movie |

In a link such as `/api/movies/:id`, `:id` means the ID of the record.

For example:

```text
/api/movies/MOV-001
```

## 4. Sign in before changing data

You can view records without signing in. To add, edit, or delete records, you need an authentication token.

### Step 1: Register

In Postman, create a request:

```http
POST http://localhost:3000/api/auth/register
```

Choose **Body → raw → JSON** and enter:

```json
{
  "email": "student@example.com",
  "password": "yourpassword"
}
```

Use your own email and password.

### Step 2: Log in

Send:

```http
POST http://localhost:3000/api/auth/login
```

Use the same JSON body:

```json
{
  "email": "student@example.com",
  "password": "yourpassword"
}
```

The response should include an authentication token. Copy the ID token.

### Step 3: Add the token to a request

For any request that adds, edits, or deletes data:

1. Open the **Authorization** tab in Postman.
2. Choose **Bearer Token**.
3. Paste your ID token.

You can also add this header yourself:

```text
Authorization: Bearer YOUR_ID_TOKEN
```

If your token expires, use the refresh endpoint:

```http
POST http://localhost:3000/api/auth/refresh
```

Body:

```json
{
  "refreshToken": "YOUR_REFRESH_TOKEN"
}
```

Use the new token returned by the API.

## 5. Movies

Movies store the main information about each film.

**Available requests**

| What you want to do | Method | URL |
|---|---|---|
| View all movies | GET | `/api/movies` |
| View one movie | GET | `/api/movies/:id` |
| Add a movie | POST | `/api/movies` |
| Add several movies | POST | `/api/movies/bulk` |
| Replace a movie | PUT | `/api/movies/:id` |
| Edit some movie details | PATCH | `/api/movies/:id` |
| Delete a movie | DELETE | `/api/movies/:id` |

**Example: Add a movie**

Choose POST, then enter this in **Body → raw → JSON**:

```json
{
  "title": "Interstellar",
  "description": "A science fiction movie about space exploration.",
  "releaseYear": 2014,
  "genreId": "GEN-002",
  "directorId": "DIR-001",
  "duration": 169,
  "rating": 8.7,
  "receivedOscar": true,
  "posterURL": "https://example.com/interstellar.jpg"
}
```

**Important movie fields**

- `title` – movie title
- `description` – short story or summary
- `releaseYear` – year the movie was released
- `genreId` – ID of the movie's genre
- `directorId` – ID of the movie's director
- `duration` – length of the movie
- `rating` – movie rating
- `receivedOscar` – `true` or `false`
- `posterURL` – link to the movie poster

The API generates the `movieId` automatically. Do not include it when adding a movie if automatic ID generation is enabled.

Use `releaseYear`. Do not use `year` as a replacement field.

## 6. Genres

Genres are the categories that movies belong to, such as Action, Comedy, Drama, or Science Fiction.

| What you want to do | Method | URL |
|---|---|---|
| View all genres | GET | `/api/genres` |
| View one genre | GET | `/api/genres/:id` |
| Add a genre | POST | `/api/genres` |
| Add several genres | POST | `/api/genres/bulk` |
| Replace a genre | PUT | `/api/genres/:id` |
| Edit some genre details | PATCH | `/api/genres/:id` |
| Delete a genre | DELETE | `/api/genres/:id` |

**Example: Add a genre**

```json
{
  "genreName": "Science Fiction",
  "description": "Movies about science, future technology, or space."
}
```

The API generates the `genreId`.

## 7. Directors

Directors are the people who direct movies.

| What you want to do | Method | URL |
|---|---|---|
| View all directors | GET | `/api/directors` |
| View one director | GET | `/api/directors/:id` |
| Add a director | POST | `/api/directors` |
| Add several directors | POST | `/api/directors/bulk` |
| Replace a director | PUT | `/api/directors/:id` |
| Edit some director details | PATCH | `/api/directors/:id` |
| Delete a director | DELETE | `/api/directors/:id` |

**Example: Add a director**

```json
{
  "firstName": "Christopher",
  "lastName": "Nolan",
  "nationality": "British-American",
  "birthyear": 1970
}
```

The API generates the `directorId`.

## 8. Actors

Actors are the real people who perform in movies.

| What you want to do | Method | URL |
|---|---|---|
| View all actors | GET | `/api/actors` |
| View one actor | GET | `/api/actors/:id` |
| Add an actor | POST | `/api/actors` |
| Add several actors | POST | `/api/actors/bulk` |
| Replace an actor | PUT | `/api/actors/:id` |
| Edit some actor details | PATCH | `/api/actors/:id` |
| Delete an actor | DELETE | `/api/actors/:id` |

**Example: Add an actor**

```json
{
  "firstName": "Matthew",
  "lastName": "McConaughey",
  "nationality": "American",
  "birthyear": 1969
}
```

The API generates the `actorId`.

## 9. MovieActors (actor and character assignments)

This collection connects an actor to a movie. It also saves the name of the character the actor plays.

For example: Matthew McConaughey is an actor, and Cooper is the character he plays in Interstellar.

| What you want to do | Method | URL |
|---|---|---|
| View all assignments | GET | `/api/movieActors` |
| View one assignment | GET | `/api/movieActors/:id` |
| Add an assignment | POST | `/api/movieActors` |
| Add several assignments | POST | `/api/movieActors/bulk` |
| Replace an assignment | PUT | `/api/movieActors/:id` |
| Edit an assignment | PATCH | `/api/movieActors/:id` |
| Delete an assignment | DELETE | `/api/movieActors/:id` |

**Example: Assign an actor to a movie**

```json
{
  "movieId": "MOV-001",
  "actorId": "ACT-001",
  "characterName": "Cooper"
}
```

Use IDs that already exist in the Movies and Actors collections.

Deleting this assignment removes the connection between the actor and movie. It is not the same as deleting the actor record.

The API generates the `movieActorId`.

## 10. Reviews

Reviews store what viewers think about a movie.

| What you want to do | Method | URL |
|---|---|---|
| View all reviews | GET | `/api/reviews` |
| View one review | GET | `/api/reviews/:id` |
| Add a review | POST | `/api/reviews` |
| Add several reviews | POST | `/api/reviews/bulk` |
| Replace a review | PUT | `/api/reviews/:id` |
| Edit some review details | PATCH | `/api/reviews/:id` |
| Delete a review | DELETE | `/api/reviews/:id` |

**Example: Add a review**

```json
{
  "movieId": "MOV-001",
  "reviewerName": "Juan",
  "rating": 9,
  "comment": "An excellent movie with an engaging story.",
  "reviewDate": "2026-12-11"
}
```

Use a `movieId` that belongs to an existing movie. The API generates the `reviewId`.

## 11. Add many records at once (Bulk)

A bulk request lets you add several records in one request instead of sending them one by one.

For movies, the request uses a `movies` list:

```http
POST /api/movies/bulk
```

```json
{
  "movies": [
    {
      "title": "Interstellar",
      "description": "A science fiction movie about space.",
      "releaseYear": 2014,
      "genreId": "GEN-002",
      "directorId": "DIR-001",
      "duration": 169,
      "rating": 8.7,
      "receivedOscar": true,
      "posterURL": "https://example.com/interstellar.jpg"
    },
    {
      "title": "Inception",
      "description": "A thriller about dreams.",
      "releaseYear": 2010,
      "genreId": "GEN-002",
      "directorId": "DIR-001",
      "duration": 148,
      "rating": 8.8,
      "receivedOscar": true,
      "posterURL": "https://example.com/inception.jpg"
    }
  ]
}
```

For the other collections, the earlier project documentation describes a `records` list. Example:

```json
{
  "records": [
    {
      "genreName": "Drama",
      "description": "Stories about emotional experiences."
    },
    {
      "genreName": "Comedy",
      "description": "Movies made to entertain through humor."
    }
  ]
}
```

Check the bulk controller for each collection to confirm whether it expects `records` or another property. The project notes describe a maximum of 450 records per request; verify this limit in the code before relying on it.

## 12. How record IDs work

The API creates an ID when a new record is added. This means you normally do not need to make up an ID yourself.

| Data | ID example |
|---|---|
| Movie | `MOV-001` |
| Genre | `GEN-001` |
| Director | `DIR-001` |
| Actor | `ACT-001` |
| MovieActor assignment | `MAC-001` |
| Review | `REV-001` |

The project is intended to use shared Firestore counters in a collection named `_idCounters`. The website and backend should use the same counters so they do not generate conflicting IDs.

The intended counter documents are:

```text
_idCounters/movies
_idCounters/genres
_idCounters/directors
_idCounters/actors
_idCounters/movieActors
_idCounters/reviews
```

The project notes say that Firestore transactions are used to help prevent duplicate IDs. You should still test ID generation from both the website and API to confirm that they stay synchronized.

## 13. Common response codes

When you send a request, the API returns a status code. It helps explain what happened.

| Code | Meaning | What it usually tells you |
|---|---|---|
| 200 | Success | The request worked |
| 201 | Created | A new record was added |
| 400 | Bad Request | Some information is missing or invalid |
| 401 | Unauthorized | You need a valid token |
| 404 | Not Found | The requested record could not be found |
| 500 | Server Error | Something went wrong on the backend |

Examples of possible error messages:

**Missing information**

```json
{
  "message": "Please provide all required movie information. Missing: title"
}
```

**Record does not exist**

```json
{
  "message": "Movie not found"
}
```

These are examples from the earlier documentation draft. The exact response can differ depending on the controller.

## 14. Test the API using Postman

Follow these steps:

1. Start the backend with `npm start`.
2. Open Postman.
3. Create a new request.
4. Enter the full URL, such as `http://localhost:3000/api/movies`.
5. Select the method (GET, POST, PUT, PATCH, or DELETE).
6. If you are sending data, open **Body → raw → JSON** and enter your JSON.
7. If you are adding, editing, or deleting, add your Bearer token in **Authorization**.
8. Click **Send**.
9. Check the status code and response to see whether the request worked.

## 15. Quick reminders

- Use **GET** to view records.
- Use **POST** to add records.
- Use **PUT** to replace a whole record.
- Use **PATCH** to change only selected fields.
- Use **DELETE** to remove a record.
- Sign in and use a Bearer token before adding, editing, or deleting.
- Let the API generate record IDs when automatic ID generation is enabled.
- Use `releaseYear` for a movie's release year.
- Use `posterURL` for the poster link.
- Use existing `movieId` and `actorId` values when creating a MovieActor assignment.

---

## Note about accuracy

This guide is written in simpler language, but some details still need to be checked against the current backend code and tested in Postman. In particular, verify the exact response fields, bulk request formats, maximum bulk size, authentication requirements, and shared ID counter behavior before using this as the final technical specification.
