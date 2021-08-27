## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information
* `POST /api/users` - sign-up/ add new user
* `PATCH /api/users` - edits user information
* `DELETE /api/user` - deletes user account

### `session`
* `POST /api/session` - log-in a user
* `DELETE /api/session` - log-out a user

### `posts`
* `GET /api/posts` - returns relevant posts
* `GET /api/posts/:id` - returns the post
* `POST /api/posts` - creates a new post
* `PATCH /api/posts/:id` - edits a post
* `DELETE /api/posts/:id` - deletes a post

### `comments`
* `GET /api/comments` - returns relevant comments
* `POST /api/comments` - creates a new comment
* `PATCH /api/comments/:id` - edits a comment
* `DELETE /api/comments/:id` - deletes a comment

### `likes`
* `POST /api/likes` - likes a post
* `DELETE /api/likes` - unlikes a post