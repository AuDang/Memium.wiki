# /login
## Log in page
### This page displays a log in form
* GET /login
* POST /login

# /signup
### This page displays a signup form
* GET /signup
* POST /signup

# /
### This page displays the 10 most recent memes with their likes/dislikes, as well as the login, signup, and signout button. 
* GET /
* POST /meme/:id/memelikes
* DELETE /meme:id/memelikes
* POST /meme:id/memedislikes
* DELETE /meme:id/memedislikes

# /meme

# /meme/:id

# /meme/:id/comments