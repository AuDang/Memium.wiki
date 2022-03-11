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
### This page displays the 10 most recent memes with their meme name, likes/dislikes, as well as the login, signup, and signout button. 

* GET /
* GET /meme/:id
* GET /meme/create

# /meme/create
### This page shows all the required fields needed for creating a new meme
* POST /meme/create

# /meme/:id
### This page displays a single meme with its description, author, comments, like & dislike button, total count of likes, post comment field & button

* GET /meme/:id
* POST /meme/:id/likes
* DELETE /meme/:id/likes
* POST /meme/:id/comments
* DELETE /meme/:id/comments/:id

# NavBar

### NavBar is displayed at the top right of all pages, and contains links to: 
* GET /login
* GET /signup
* GET /meme/create
* GET /



