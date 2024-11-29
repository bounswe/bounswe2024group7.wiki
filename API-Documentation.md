This the API documentation for FitnessFact. There are general information about endpoints in this wikipage. In order to see example request and response formats for each endpoint open the [OpenAPI specification file](https://github.com/bounswe/bounswe2024group7/blob/5900f79b4c6628a9bdd943b756a0eccee109e7b1/backend/fitnessfact.yaml) in [Swagger Editor](https://editor.swagger.io).

## Authorization Overview

The API requires authentication for certain endpoints to ensure that only authorized users can perform specific actions. To authenticate, you need to obtain a session token via the login process, which should be included in the `x-session-token` header for all protected endpoints.

### Authentication Flow
1. **Register**: New users can register via the `/auth/register` endpoint.
2. **Login**: Once registered, users can log in using the `/auth/login` endpoint. After successful login, a session token will be returned, which should be included in the `x-session-token` header for subsequent requests that require authentication.
3. **Logout**: To log out and invalidate the session, use the `/auth/logout` endpoint.

### Authorization Header
For endpoints that require authentication, you must include the `x-session-token` in the request header.

Example of how to include the token in the request header:
```http
x-session-token: <session_token>
```


## Authentication Endpoints

| **Method** | **Endpoint**                  | **Description**                               | **Authentication** |
|------------|-------------------------------|-----------------------------------------------|---------------------|
| POST       | `/auth/register`          | Register a new user in the system.            | No                  |
| POST       | `/auth/login`             | Log in a user and retrieve a session token.   | No                  |
| POST       | `/auth/logout`             | Log out the authenticated user.    | Yes |
| GET        | `/auth/user`           | Retrieve the authenticated user's profile.    | Yes                 |

---

## User Endpoints

| **Method** | **Endpoint**                                        | **Description**                                          | **Authentication** |
|------------|-----------------------------------------------------|----------------------------------------------------------|---------------------|
| GET        | `/api/user/{username}`                              | Retrieve user profile by username.                       | No                  |
| POST       | `/api/user/{username}/follow`                       | Follow a user by username.                              | Yes                 |
| DELETE     | `/api/user/{username}/follow`                       | Unfollow a user by username.                            | Yes                 |
| GET        | `/api/user/{username}/following`                    | Get the list of users that the specified user is following. | No                |
| GET        | `/api/user/{username}/followers`                    | Get the list of followers of the specified user.         | No                  |


## Post Endpoints

| **Method** | **Endpoint**                      | **Description**                                           | **Authentication** |
|------------|-----------------------------------|-----------------------------------------------------------|---------------------|
| GET        | `/api/posts`                     | Fetch all posts. Optionally filter by tags (`tags`).       | No                  |
| POST       | `/api/posts`                     | Create a new post with content and tags.                  | Yes                 |
| GET        | `/api/posts/user/{username}`     | Retrieve posts created by a specific user.                | No                  |
| GET        | `/api/posts/random`              | Fetch random posts. Optionally, specify count (`count`).   | No                  |
| POST       | `/api/posts/{postId}/like`       | Like a specific post.                                     | Yes                 |
| DELETE     | `/api/posts/{postId}/like`       | Unlike a specific post.                                   | Yes                 |
| POST       | `/api/posts/{postId}/bookmark`   | Bookmark a specific post.                                 | Yes                 |
| DELETE     | `/api/posts/{postId}/bookmark`   | Remove bookmark from a specific post.                    | Yes                 |
| GET        | `/api/posts/bookmarked`          | Retrieve bookmarked posts of the authenticated user.      | Yes                 |
| DELETE     | `/api/posts/{postId}`            | Delete a specific post created by the authenticated user. | Yes                 |

---

## Search Endpoints

| **Method** | **Endpoint**      | **Description**                              | **Authentication** |
|------------|-------------------|----------------------------------------------|---------------------|
| GET        | `/api/search`     | Search for resources using a query parameter (`q`). | No          |

---

## Training Program Endpoints

| **Method** | **Endpoint**                                          | **Description**                                         | **Authentication** |
|------------|-------------------------------------------------------|---------------------------------------------------------|---------------------|
| GET        | `/api/training-programs`                             | Retrieve all training programs.                         | No                  |
| POST       | `/api/training-programs`                             | Create a new training program.                          | Yes                 |
| GET        | `/api/training-programs/{id}`                        | Retrieve a training program by ID.                      | No                  |
| DELETE     | `/api/training-programs/{id}`                        | Delete a specific training program by ID.               | Yes                 |
| POST       | `/api/training-programs/{trainingProgramId}/exercises/{exerciseId}/complete`  | Mark an exercise as completed in a training program.    | Yes                 |
| POST       | `/api/training-programs/{trainingProgramId}/exercises/{exerciseId}/uncomplete` | Unmark an exercise as incomplete in a training program. | Yes                 |
| POST       | `/api/training-programs/{trainingProgramId}/complete` | Mark a training program as completed.                   | Yes                 |
| POST       | `/api/training-programs/{programId}/join`            | Join a specific training program.                       | Yes                 |
| DELETE     | `/api/training-programs/{programId}/leave`           | Leave a specific training program.                      | Yes                 |
| GET        | `/api/training-programs/{programId}/participants`    | Get a list of usernames of participants in a training program. | No              |
| GET        | `/api/training-programs/trainer/{username}`          | Get all training programs by a specific trainer.        | No                  |
| GET        | `/api/training-programs/joined/{username}`           | Get all training programs that a user has joined.       | No                  |


---

## Exercise Endpoints

| **Method** | **Endpoint**                   | **Description**                           | **Authentication** |
|------------|--------------------------------|-------------------------------------------|---------------------|
| GET        | `/api/exercises`              | Retrieve all exercises available in the system.           | No                  |

---

## Tag Endpoints

| **Method** | **Endpoint**                      | **Description**                                           | **Authentication** |
|------------|-----------------------------------|-----------------------------------------------------------|---------------------|
| GET        | `/api/tags`                      | Retrieve all available tags.                              | No                  |
