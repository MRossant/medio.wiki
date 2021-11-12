# Backend Routes

# HTML
+ `GET /` `StaticPagesController#root`

# API Endpoints
## `session`
+ `POST` `/api/session` - creates a new session by assigning a unique session token for the user. This will log in the user.
+ `DELETE` `/api/session` - Ends a user's session by removing their unique session token. This will log out the user. 

## `users`
+ `GET` `/api/users/:user_id` - return user's information (as well as any associated link, i.e. stories, claps, bookmarks).
+ `POST` `/api/users/` - creates a new user and saves that user's info the the database.
+ `PATCH` `/api/users/:user_id` - edit the user's information and saves the user to the backend.

## `stories`
+ `GET` `/api/stories` - returns the user's home feed with stories from followed users. 
+ `GET` `/api/stories/:story_id` - returns the selected story as well as its author, the number of claps (likes), and all responses (comments) from that story.
+ `POST` `/api/stories` - allows the user to create a story and renders that story's show view.
+ `DELETE` `/api/stories/:story_id` - allows the user to delete a story if the story's author id matches the user id. 
+ `PATCH` `/api/stories/:story_id` - allows the user to edit a story if the story's author id matches the user id. 

## `responses`
+ `GET` `/api/responses/:response_id` - shows the selected response and optional all child responses. 
+ `POST` `/api/stories/:story_id/responses` - allows the user to post a response to another user's response or story. 
+ `PATCH` `/api/responses/:response_id` - allows the user to edit their response.
+ `DELETE` `/api/responses/:response_id` - allows the user to delete their response.

## `claps`
+ `POST` `/api/stories/:story_id/claps` - allows user to add a clap on a story.
+ `POST` `/api/responses/:response_id/claps` - allows user to add a clap on a response.
+ `DELETE` `/api/claps/:clap_id` - allows user to delete a clap from a story or response.

## `bookmarks`
+ `GET` `/api/bookmarks` - returns all of the current user's bookmarks.
+ `POST` `/api/bookmarks` - saves the bookmark to the backend. 
+ `DELETE` `/api/bookmarks/:bookmarkId` - allows the user to delete a bookmark. 
