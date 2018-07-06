# Routes

## HTML 

* `GET /` `StaticPagesController#root`

## API Endpoints

### users: 
* `GET /api/users/:id` - returns specific user profile
* `POST /api/users` - sign up new user

### session 
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 

### tracks
* `GET /api/tracks/` - returns track index for logged in user (or generic index if logged out)
* `GET /api/tracks/:id` - returns specific track 
* `POST /api/tracks` - creates a track for the logged in user 
* `PATCH /api/tracks/:id` - edit a track
* `DELETE /api/tracks/:id` - delete a track 

### comments
* `GET /api/tracks/:id/comments` - returns comments for a track
* `DELETE /api/comments/:id` - deletes a comment 
* `GET /api/users/:id/comments` - returns comments for a user

## Frontend Routes 
* `/` - landing page
* `/stream` - track index
* `/users/:userId` - user profile 
* `/upload` - upload form
* `/tracks/:trackId` - track show

Note: Frontend routes doesn't include many forms (edit/login/signup) since these are handled by modals. 