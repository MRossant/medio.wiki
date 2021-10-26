# Backend Routes

# HTML
+ `GET /` `StaticPagesController#root`

# API Endpoints
## `session`
+ `POST` `/api/session` - creates a new session by assigning a unique session token for the user. Upon sign in, the user will be redirected to their home feed.
+ `DELETE` `/api/session` - Ends a user's session by removing their unique session token. This will log out the user. 

## `users`
+ `GET` `/api/users/:userId - redirects to the logged in user's show page, displaying their name, follower count and stories. 
+ `POST` `/api/users/` - creates a new user and redirects to their home feed.
+ `PATCH` `/api/users/:userId - redirect to the logged in user's show page, allowing them to edit their own details (such as handle, bio, profile picture etc...).

## `stories`
+ `GET` `/api/stories` - returns the user's home feed with stories from followed users. 
+ `GET` `/api/stories/:storyId` - returns the selected story and displays it's author, the number of claps (likes), and all responses (comments) from that story.
+ `POST` `/api/stories` - allows the user to create a story and renders that story's show page.
+ `DELETE` `/api/stories/:storyId` - allows the user to delete a story if the story's author id matches the user id. Once deleted, it will redirect the user to their home feed. 
+ `PATCH` `/api/stories/:storyId` - allows the user to edit a story if the story's author id matches the user id. Once updated, it will redirect to the user's story show page.

## `responses`
+ `GET` `/api/responses/:responseId` - shows the selected response and optional all child responses. 
+ `POST` `/api/stories/:storyId/responses` - allows the user to post a response to another user's response or story. 
+ `PATCH` `/api/responses/:responseId` - allows the user to edit their response.
+ `DELETE` `/api/responses/:responseId` - allows the user to delete their response.

## `claps`
+ `POST` `/api/stories/:storyId/claps` - allows user to add a clap on a story.
+ `POST` `/api/responses/:responseId/claps` - allows user to add a clap on a response.
+ `DELETE` `/api/claps/:clapId` - allows user to delete a clap from a story or response.