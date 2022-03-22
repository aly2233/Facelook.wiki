# HTML
* `GET / StaticPagesController#root`
# API Endpoints
## Users
* `GET /api/users` - Returns front page of all users
* `GET /api/users/:id` - Returns a user's profile page
* `POST /api/users` - Create a user
* `DELETE /api/users/:id` - Delete a user
* `PATCH /api/users/:id` - Update a user
## Posts
* `POST /api/posts` - Create a post
* `DELETE /api/posts/:id` - Delete a post
* `PATCH /api/posts/:id` - Updates a post
## Comments
* `POST /api/comments` - Create a comment
* `DELETE /api/comments/:id` - Delete a comment
* `PATCH /api/comments/:id` - Update a comment
## Likes
* `POST /api/posts/:postId/likes` - Likes a post
* `POST /api/comments/:commentId/likes` - Likes a comment
* `DELETE /api/likes/:id` - Removes a like
## Session
* `POST /api/session` - Start new session
* `DELETE /api/session` - Ends session