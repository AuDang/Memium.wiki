# User Stories 
## Users
### Sign Up
* As an unregistered user, I want to be able to create an account via the signup button within the nav bar at the top.
    * When I'm on the `/signup` page:
        * I would like to be able to enter a username, email, and password. 
            * There should also be a confirm password field so the user will know that they have inputted the correct password
        * I would like the website to log me in upon successful account creation. 
    * When I enter invalid information within the signup form:
        * I would like to be notified of any invalid or empty text fields while also having the valid fields being 
          repopulated with my valid entries.
            * So that I can try again without having to reinput all of my information.
  

### Log in
* As a user w/ an account, but not signed in yet,  I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the log in form.
            * So that I can seamlessly access the site's functionality
        * I would like the option to cancel and redirect me to the home page. 
    * When I enter invalid data on the log in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.


### Log Out
* As a logged in user I want to log out via an easy find log out button on the navigation bar, preferably where I would find the log in button when I am not logged in.
    * While on any page of the site:
        * I can log out of my account and after successfully doing so:
            * I want to be redirected back to the `/` home page 
            * Access to the sites main functionality will be revoked until the user logs back in again
            


### Demo User 
* As an unregistered user, I would like an easy to find button within the navigation bar on both the `/signup` and `/login` pages to allow me 
  to visit the site as a guest without the need to sign up or log in.
    * When I'm on either the `/signup` or `/login` pages:
        * I can click on a Demo User button to log me in and allow me access as a guest user. 
        * I can still have the ability to sign up for the website at any point via clicking the signup button.
        * I should still have full functionality to search for memes:
            * But there will be no access to post or like a meme until a user account has been created.


## Memes
### Create Memes
* As a logged in user, I want to be able to post new Memes.
    * When I’m on the `/new-meme` page:
        * There should be a "Create New Meme" button where I can paste the link of a meme to submit a new meme.
                * So that I can share my thoughts and memes with my friends.


### Viewing a Meme
* As a logged in or logged out user of Meme-ium, I want to be able to view a selection of the most recent memes.
    * When I'm on the memes page:
        * I can view the most recently posted memes and all of it's associated contents.
        * From the list of assorted memes, I can click on a specific meme and be directed to that `/meme:id`
* As a logged in or logged out user of Meme-ium, I want to be able to view a specific meme along with its associated 
  comments, likes, and descriptions

 
### Viewing Comments
* As a logged in or logged out user of Meme-ium, I want to be able to view the comments associated to a specific `/meme/:id`.
    * When I'm on the `/meme/:id` page:
        * I can view all comments assorted by most recent. 
 
### Add a Comment
* As a logged-in user, I want to be able to post new Comments on Memes.
    * When I'm on the `/meme/:id` page:
        * I want to find a textarea to add Comment with a “Submit Comment” button below the Meme 
        * I can write and submit a new Comment.
            * So that I can share my thoughts with my friends and Meme creators.

### Deleting a Comment
* As a logged in user, I want to be able to delete my comment by clicking a delete button associated with the meme.
    * When I'm on the `/meme/:id` page:
        * I can click "Delete" to permanently delete a comment I have posted
        * I should be prompted to confirm that I want to delete the comment
        * If deletion is successful, the page should reset, and the comment should be removed from the list 

### Editing a Comment
* As a logged in user, I would like to be able to edit a comment that I have made on a meme
    * When I'm on the `/meme/:id/comments` page:
        * There should be a pull down tab within the comment with "Edit" 
        * I want to find a textarea to edit an existing Comment with a “Submit Comment” button below the Meme
* I can edit and submit an existing comment.
    * So that I can share my thoughts with my friends and Meme creators.


### Adding a Like 
* As a logged in user, I want to be able to upvote or downvote memes.
    * When I'm on the `/memes/:id` page:
        * I can click a button to upvote or downvote the meme.
            * So that I can show if I like or dislike a meme.
            * Both buttons will be on the bottom left of each meme
            * The total of the difference between upvotes and downvotes will be displayed as a total between the two buttons


## Search Bar
### Search
* As a user I would like to be able to search for a meme via a search button within the navbar:  
   * Within the search function:
      * I want to be able to find a meme that contains a keyword of what I am looking for within the title
 