# API Routes
### This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Meme Comments
### A logged in user may delete their comments, removing it from the list of meme comments without causing a redirect or refresh
`DELETE /meme/:id/comments/:id`


## Meme Likes
### A logged in user can like or unlike a meme that updates immediately without causing a redirect or refresh
`POST /meme/:id/likes`
`PUT /meme/:id/likes`
`DELETE /meme/:id/likes`
