## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass
    * So that I can try again to input the data required to sign up.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass
      * So that I can try again to input the data required to log in.

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on the login page to allow me to navigate the site as a guest without signing up or logging in.
  * When I'm on the login page:
    * I can click on a Demo User button to log in and grant me privileges that a logged user would have.
      * So that I can test the site's features and functionality without needing to enter credentials.

### Log Out

* As a logged-in user, I want to be able to log out via an easy-to-find log-out button.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the most recent Tweets.
      * So that I can easily log out to keep my information secure.

## Tweets

### Add a Tweet

* As a logged-in user, I want to post a tweet for others to read.
  * When I'm on the `/compose/tweet` page:
    * I can post a new tweet.
      * So that others that follow me can read what I just posted.

### Reading Tweets

* As a logged-in user, I want to be able to view all recent tweets of other users that I follow
  * When I'm on the `/:username/tweets/:id` page:
    * I can view the most recently posted tweets
      * So that I can peruse to either add a comment or navigate to that user's profile

* As a logged in _or_ logged out user, I want to be able to navigate to another user profile and view all the tweets that user has posted.
  * When I'm on the `/:username` page:
    * I can view the most recent posts that the user has posted.
    * I can also view all the comments that each tweet has.

### Posting Tweets
* As a logged-in user, I want to be able to create a new Tweet
  * When I'm on the `/home` page:
  * I can post a new tweet, which will render it as the most recent tweet.
  * Other users, who follow me, will see it as the most recent tweet on their feed

### Updating Tweets
* As a logged-in user, I want to be able to update a previous Tweet I wrote
  * When I'm on `/:username/tweets/:id` or finding a previous tweet that was created by me:
  * I can update the content for that tweet.
  * This will also update the "updated_at" data 

### Deleting Tweets
* As a logged-in user, I want to be able to delete previous tweets I have created
  * When I'm on `/:username/tweets/:id` or finding a previous tweet that was created by me:
  * I want to delete the tweet

## Comments

### Add a comment to a Tweet

* As a logged-in user, I want to add a comment to an existing tweet
  * When I'm on `/:username/tweets/:id` or finding a previous tweet:
    * I can add a comment to a Tweet that will render underneath the tweet
    * This will increment the total number of comments that the tweet has
    * This action will also render in the litter feed as the most recent tweet

### Viewing Comments

* As a logged-in user _or_ logged out user, I want to be able to view comments that a tweet has
  * When I'm on the `/:username/tweets/:id` or on the user's profile page I can click on a tweet so:
    * I can view that tweet and all of its comments 

### Updating Comments

* As a logged-in user, I want to be able to edit previous comments I posted 
  * When I'm on the `/:username/tweets/:id` page:
    * I can update the content data I previously input

### Deleting a Comment

* As a logged-in user, I want to be able to delete previous comments I posted
  * When I'm on the `/:username/tweets/:id` page
    * I can remove a comment I previously posted from that specific tweet

## Likes

### Like a Tweet

* As a logged-in user, I want to be able to like a tweet
  * When I'm on the `/:username` or `/:username/tweets/:id` page:
    * I should be able to click an icon that will like that comment
    * This action will update the total amount of likes that a comment has

### Viewing Likes

* As a logged-in user, I want to be able to view all the likes for a specific tweet
  * When I'm on the `/:username/likes` or `/:username/tweets/:id` page:
    * I can view the total amount of likes that should be rendered next to the like icon
    * I can view all liked tweets on my profile page

### Deleting my like

* As a logged-in user, I want to be able to remove my like from a previous post
  * When I'm on the `/:username/likes` or `/:username/tweets/:id` page:
    * I can delete a previously posted like
    * This action should also remove the liked tweet from my profile page

## Followers

### Follow a user

* As a logged-in user, I want to be able to follow another user
  * When I'm on the /:username page:
    * I can click the "follow" button that will now allow me to view that person's tweets in my litter feed
    * This action should update the total amount of followers they have
    * This action should also notify the user that they have a new follower and show the account

### View all followers

* As a logged-in user, I want to be able to able to view all users that follow me
  * When I'm on the `/:username/followers` page
    * I can view all users that are currently following me
    * I should see whether or not I am also following those users

### Removing a Follower

* As a logged-in user, I want to be able to remove a current follower
  * When I'm on the `/:username/followers` page
    * I want to be able to stop a follower from following my page and reading all me recent tweets