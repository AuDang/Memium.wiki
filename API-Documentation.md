#API Routes
### This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Meme Comments
### A user can view their comments on a specified meme
`GET /meme/:id/comments`
### A logged in user may delete one of their comments, removing it from the list of Meme comments without causing a redirect or refresh
`DELETE /meme/:id/comments/:id`

## Meme Likes

