# Users

### Sign Up
* As an unregistered and unauthorized user I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * I would like to use a form to sign up for an account using an email address, username and password.
        * Upon successful form submission I'd like to be logged in to the site and redirected to the collection page.
    * When I enter invalid data on the sign-up form
        * I would like to be informed of what data was incorrect and repopulate my form with the valid data I've already entered (Not the password).
            * So that I can try again without having to re-enter all of the data.

### Log In
* As a registered and unauthorized user I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my username and password into a form.
        * I would like to be redirected to the Collection page upon successful submission of the log-in form.
            * So that I can add to my collection.
    * When I enter invalid data on the log-in form:
        * I would like to be notified of what data was invalid and I want the form to repopulate the valid data I've already entered (Not the password).
            * So that I don't have to re-enter things that were correct.

### Log Out
* As a registered and authorized user I want to be able to log out of the website via a button in the navbar.
    * While on any page of the site:
        * I would like to be able to click a button to log out and be redirected to the splash page.
            * So that I can protect my privacy and keep my information secure.

### Demo User
* As an unregistered and unauthorized user I would like to easily find a button in the navbar to allow me to visit the site as a guest without signing up or logging in.
    * While on the splash page of the site:
        * I can click on Demo User button to log in and access the site as a normal user.
            * So that I can test the site without entering any credentials.

# Collections 
### Read
- As a logged in user, I want to be able to see all of the collections that I have created. 
    - While on the `/collections` page:
        - I want to be able to see and organize all of the collections connected to me as a user.

### Create
- As a logged in user, I want to be able to create new collection my games
    - While on the `/collections` page:
        - I want to be able to select a name, Description, and a collection image  for the collection I am creating
        - After submitting the new collection I want the newly created collection to populate onto the `/collections` page
            - So I can see all the collections I have to better organize my games

### Edit
- As a logged in user, I want to be able to edit a collection I have created.
    - While on the `/collections` page:
        - I want to be able to change my collections name, Description, and a collection image.
        - After submitting the collection edit, I want the newly  edited collection to populate onto the `/collections` page
            - So I can see all the collections I have to better organize my games


### Delete
- As a logged in user, I want to be able to delete a collection I have created.
    - While on the `/collections` page:
        - I want to be able to delete my collections.
        - After deleting the collection , I want the newly deleted collection to disappear on the `/collections` page
            - So I can see all the collections I have to better organize my games

# Games
### Read
- As a logged in user, I want to be able to see all of the games that I have added to my collection and the reviews attached to them. 
    - While on the `/collections/:id` page:
        - I want to be able to see all of the games.

### Create
- As a logged in user, I want to be able to add a game onto the collections page. 
    - While on the `/collections/:id` page:
        - I want to be able to select a title, console, genre, and a price for the game I am adding to my collection.
        - After adding the new game I want the newly added game to populate onto the `/collections/:id` page
            - So I can see all the games and value I have to better organize my games.

### Edit
- As a logged in user, I want to be able to edit a game I have added to my collection.
    - While on the `/collections/:id` page:
        - I want to be able to change my games title, console, genre, and a price.
        - After submitting the game edit, I want the newly edited game to populate onto the `/collections/:id` page
            - So I can see all the games and value I have to better organize my games.


### Delete
- As a logged in user, I want to be able to delete a game I have added to my collection.
    - While on the `/collections/:id` page:
        - I want to be able to delete my games.
        - After deleting the game, I want the newly deleted collection to disappear on the `/collections/:id` page
            - So I can see all the games and value I have to better organize my games.

# Reviews 
### Read
- As a logged in user, I want to be able to see all of the games that I have added to my collection and the reviews attached to them. 
    - While on the `/collections/:id` page:
        - I want to be able to see all of the games reviews.

### Create
- As a logged in user, I want to be able to add a review onto a particular game.
    - While on the `/collections/:id` page:
        - I want to be able to select a rating out of 5 for a game and give a short review on it.
        - After reviewing a game I want the newly added review to populate onto the game
            - So I can see all the games ratings and value I have to better organize my games.

### Edit
- As a logged in user, I want to be able to edit a review I have added to my games.
    - While on the `/collections/:id` page:
        - I want to be able to change my review rating and description.
        - After submitting the edited review, I want the newly edited review to populate onto the game
            - So I can see all the game reviews and value I have to better organize my games.


### Delete
- As a logged in user, I want to be able to delete a game review  I have created
    - While on the `/collections/:id` page:
        - I want to be able to delete my games reviews.
        - After deleting the game review , I want the newly deleted review to disappear on the `/collections/:id` page
            - So I can see all the game review and value I have to better organize my games.