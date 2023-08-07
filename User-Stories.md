# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## BangerSounds

### Create a New Song

* As a logged in user, I want to be able to post new songs.
  * When I'm on the `/songs/new` page:
    * I can write and submit a new song with its title and author.

### Viewing Songs

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent songs added to BangerSounds.
  * When I'm on the `/home` page:
    * I can view sections of songs that belong to different genres and the currently most popular ones.

* As a logged in _or_ logged out user, I want to be able to view a specific song and its associated comments and likes.
  * When I'm on the `/songs/:songId` page:
    * I can view the content of the Song, as well as the associated Comments and Likes.

* As a logged in user, I want to be able to view recently played songs, liked songs, and my playlists.
  * When I'm on the `/profile` page:
    * I can view my recently played songs, liked songs, and my playlists.


### Updating Songs

* As a logged in user, I want to be able to edit my songs by clicking an Edit button associated with the Song on my profile page.
  * When I'm on the `/profile` or `/profile/:userId/songs`:
    * I can click "Edit" to make permanent changes to songs I have posted.
      * So that I can fix any errors I make in my songs.

### Deleting Songs

* As a logged in user, I want to be able to delete my Songs by clicking a Delete button associated with the Song anywhere on my profile page.
  * When I'm on the `/profile` or `/songs/:songId`:
    * I can click "Delete" to permanently delete a FauxTweet I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.


### Viewing Comments
* As a logged in _or_ logged out user, I want to be able to view a songs comments.
  * When I'm on `/songs/:songId`:
    * I can view the content of a song and its comments.

### Create a Comment
* As a logged in user, I want to be able to add a comment to a song by hovering the song or clicking the song leading you to the song's id.
  * When I'm on the `/home`, `/profile` or `/songs/:songId`:
    * I am able to make a comment on a song or reply to a user's comment.

### Delete a Comment
* As a logged in user, I want to be able to Delete my comment to a song by clicking the song leading you to the song's id then deleting it.
  * When I'm on `/songs/:songId` and I have a comment already, I am able to delete it.