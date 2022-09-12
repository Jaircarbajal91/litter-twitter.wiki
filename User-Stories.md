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
  * When I'm on the `/home` page or by clicking the Tweet button:
    * I can post a new tweet.
      * So that others that follow me can read what I just posted.
      * This tweet will be at the top of the tweets feed.

### Reading Tweets

* As a logged-in user, I want to be able to view all recent tweets of other users
  * When I'm on the `/home` page or on /:username page:
    * I can view the most recently posted tweets of all users or the current profile user
      * So that I can peruse to either add a comment or navigate to that user's profile
      * Tweets are sorted by the most recent created/updated date

* As a logged-in user, I want to be able to navigate to another user profile and view all the tweets that user has posted.
  * When I'm on the `/:username` page:
    * I can view the most recent posts that the user has posted.
    * I can also view all the comments that each tweet has.
    * Tweets are sorted by the most recent created/updated date

### Posting Tweets
* As a logged-in user, I want to be able to create a new Tweet
  * When I'm on the `/home` page:
  * I can post a new tweet, which will render it as the most recent tweet at the top of the tweets feed.
  * Other users will see it as the most recent tweet on their feed as well.

### Updating Tweets
* As a logged-in user, I want to be able to update a previous Tweet I wrote
  * When I'm on `/tweets/:tweetId` or finding a previous tweet that was created by me:
  * I will know that the tweet was created by me because it will have an options dropdown menu on the right side of the tweet
  * I can update the content for that tweet.
  * This will also update the created_at data and move that tweet to the top of the tweet feed

### Deleting Tweets
* As a logged-in user, I want to be able to delete previous tweets I have created
  * When I'm on `/tweets/:tweetId` or finding a previous tweet that was created by me:
  * I will know that the tweet was created by me because it will have an options dropdown menu on the right side of the tweet
  * I want to be able to delete that tweet and remove it from the tweet feed

## Comments

### Add a comment to a Tweet

* As a logged-in user, I want to add a comment to an existing tweet
  * When I'm on `/tweets/:tweetId` or by finding a previously created tweet:
    * I can add a comment to the Tweet that will render underneath the tweet as the most recent comment
    * This will increment the total number of comments that the tweet has


### Viewing Comments

* As a logged-in user, I want to be able to view comments that a tweet has
  * When I'm on the `/tweets/:tweetId` or on the user's profile page I can click on a tweet so:
    * I can view that tweet and all of its comments 

### Updating Comments

* As a logged-in user, I want to be able to edit previous comments I posted 
  * When I'm on the `/tweets/:tweetId` or on the user's profile page I can click on a tweet so:
    * There will be a drop-down menu with an update and delete options
    * I can update the content data I previously input
    * This action will update the comment feed for that tweet and the content for the comment will be updated
    * The updated comment will be pushed to the top of the list as the most recent comment.

### Deleting a Comment

* As a logged-in user, I want to be able to delete previous comments I posted
  * When I'm on the `/tweets/:tweetId` or on the user's profile page I can click on a tweet so:
    * There will be a drop-down menu with an update and delete options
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