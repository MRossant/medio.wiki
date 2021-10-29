# Backend Routes

# HTML
+ `GET /` `StaticPagesController#root`

# API Endpoints
## `session`
+ `POST` `/api/session` - creates a new session by assigning a unique session token for the user. Upon sign in, the user will be redirected to their home feed.
+ `DELETE` `/api/session` - Ends a user's session by removing their unique session token. This will log out the user. 

## `users`
+ `GET` `/api/users/:user_id` - redirects to the logged in user's show page, displaying their name, follower count and stories. 
+ `POST` `/api/users/` - creates a new user and redirects to their home feed.
+ `PATCH` `/api/users/:user_id` - redirect to the logged in user's show page, allowing them to edit their own details (such as handle, bio, profile picture etc...).

## `stories`
+ `GET` `/api/stories` - returns the user's home feed with stories from followed users. 
+ `GET` `/api/stories/:story_id` - returns the selected story and displays it's author, the number of claps (likes), and all responses (comments) from that story.
+ `POST` `/api/stories` - allows the user to create a story and renders that story's show page.
+ `DELETE` `/api/stories/:story_id` - allows the user to delete a story if the story's author id matches the user id. Once deleted, it will redirect the user to their home feed. 
+ `PATCH` `/api/stories/:story_id` - allows the user to edit a story if the story's author id matches the user id. Once updated, it will redirect to the user's story show page.

## `responses`
+ `GET` `/api/responses/:response_id` - shows the selected response and optional all child responses. 
+ `POST` `/api/stories/:story_id/responses` - allows the user to post a response to another user's response or story. 
+ `PATCH` `/api/responses/:response_id` - allows the user to edit their response.
+ `DELETE` `/api/responses/:response_id` - allows the user to delete their response.

## `claps`
+ `POST` `/api/stories/:story_id/claps` - allows user to add a clap on a story.
+ `POST` `/api/responses/:response_id/claps` - allows user to add a clap on a response.
+ `DELETE` `/api/claps/:clap_id` - allows user to delete a clap from a story or response.