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
  * When I'm on the `/:username/tweet/:id` page:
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
  * When I'm on `/:username/tweet/:id` or finding a previous tweet that was created by me:
  * I can update the content for that tweet.
  * This will also update the "updated_at" data 

### Deleting Tweets
* As a logged-in user, I want to be able to delete previous tweets I have created
  * When I'm on `/:username/tweet/:id` or finding a previous tweet that was created by me:
  * I want to delete the tweet

## Comments

### Add a comment to a Tweet

* As a logged-in user, I want to add a comment to an existing tweet
  * When I'm on `/:username/tweet/:id` or finding a previous tweet:
    * I can add a comment to a Tweet that will render underneath the tweet
    * This will increment the total number of comments that the tweet has
    * This action will also render in the litter feed as the most recent tweet

### Viewing Comments

* As a logged-in user _or_ logged out user, I want to be able to view comments that a tweet has
  * When I'm on the `/username/tweet/:id` or on the user's profile page I can click on a tweet so:
    * I can view that tweet and all of its comments 

### Updating Comments

* As a logged-in user, I want to be able to edit previous comments I posted 
  * When I'm on the `/username/tweet/:id` page:
    * I can update the content data I previously input


### Deleting from my Cart

* As a logged in user, I want to be able to delete the items in my cart
  * When I'm on the `/cart` page
    * I can remove items from my cart
      * So that when I no longer want to buy the product it will no longer be in my shopping cart

### Buying all products in my Cart

* As a logged in user, I want to be able to buy all products in my shopping cart
  * When I'm on the `/cart` page
    * I can purchase all products with one click
      * So that the cart will be empty

## Reviews

### Add a Review to a Product

* As a logged in user, I want to review an item
  * When I'm on the `/products/:id` page:
    * I can add a review
      * So that I can provide feedback

### Viewing Reviews of one product

* As a logged in user, I want to be able to view a product's reviews
  * When I'm on the `/products/:id` page:
    * I can view the reviews of a product listing
      * So that I can make an informed choice about purchasing the product

### Viewing Reviews I post

* As a logged in user, I want to be able to view all reviews post by myself
  * When I'm on the `/myreviews` page:
    * I can view the reviews I post before
      * So that I can see and get easier access to the reviews I want to delete or update.

### Updating my Review

* As a logged in user, I want to be able to edit my review by clicking an Edit button associated with the review on the product page
  * When I'm on the `/products/:id` page:
    * I can update my review
      * So that I can provide updated feedback on the product

### Deleting my Review

* As a logged in user, I want to be able to delete the reviews I've posted
  * When I'm on the `/products/:id` page
    * I can delete a previously posted review
      * So that when I no longer want to give others feedback on the product or made a post in error I can remove it


## Search

### Apply searching keywords

* As a logged in _or_ logged out user, I want to be able to apply keyword searching in order to find my ideal products
  * When I'm able to see the **navigation bar**:
    * I can type keywords in the nav bar, then press enter or click on the search button
      * So that I can see all avaliable products based on my keywords on `/search` page

### Apply searching filters

* As a logged in _or_ logged out user, I want to be able to apply filter searching in order to see a product list more fits my requirement
  * When I'm on the `/search` page
    * I can click the **all filters** button, and click the filters as I want
      * So that I can see all avaliable products based on the filters I've chosen

### Apply Sorting rules

* As a logged in _or_ logged out user, I want to be able to change "sort by" rule in order that I'll find my ideal product faster, without a lot of page change and scrolling.
  * When I'm on the `/search` page
    * I can click the **Sort by** button, and click the sorting rule I need
      * So that I can see all avaliable products ordered by the property I'm caring about