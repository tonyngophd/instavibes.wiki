# API Endpoints
## users
*  **_GET /api/users_** - returns the user information
*  **_POST /api/users_ ** - sign up

# Session
***

Log in
Log out 

# posts

***
*  **GET /api/posts** - returns relevant posts (filtered by data/params)
*  **GET /api/posts/:id** - returns posts
*  **POST /api/posts** - creates a posts
*  **PATCH /api/posts/:id** - edit a post
*  **DELETE /api/posts/:id** - remove a post




# Users

***


* **GET /api/users/:id** - returns the user information
* **POST /api/users** - sign up


# * session

***

* **POST /api/session** - log in
* **DELETE /api/session **- log out


# Posts

***

 
* **GET /api/posts - returns relevant posts (filtered by data/params)
* **GET /api/posts/:id - returns posts
* **POST /api/posts - creates a posts
* **PATCH /api/posts/:id - edit a post
* **DELETE /api/posts/:id - remove a post

# Likes

***

* POST /api/likes - like a photo or a comment
* DELETE /api/likes - unlike a photo or a comment

# Comments

***

* GET /api/posts/:post_id/comments - return all the comments on a post
* POST /api/posts/:post_id/comments - comment on a post
* UPDATE /api/posts/:post_id/comments/:id - edit a comment on a post
* DELETE /api/posts/:post_id/comments - delete a comment on a post


# Stories

***

*  GET /api/stories - returns relevant stories (filtered by data/params)
*  GET /api/stories/:id - returns story
*  POST /api/stories - creates a story
*  DELETE /api/stories/:id - remove a story
Note: Just like in actual Instagram, you cannot edit(PATCH) a story once it is posted

