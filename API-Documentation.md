## Backend API Routes

### Users

* Get all Users : `GET` `api/users`

* Sign up a user : `POST` `api/users/signup`

* Log in a user : `POST` `api/users/login`

* Get user by ID : `GET` `api/users/:userId`


### Tweets


* Get all tweets : `GET` `api/tweets/home`

* Get all users tweets : `GET` `api/tweets/:username`

* Create a tweet: `POST` `api/tweets`

* Update a tweet: `PUT` `api/tweets/:tweetId`

* Delete a tweet: `DELETE` `api/tweets/:tweetId`

  

### Comments


* Get all comments: `GET` `api/comments`

* Create a comment on a tweet: `POST` `api/comments/:tweetId`

* Update a comment: `PUT` `api/comments/:commentId`

* DELETE one comment: `DELETE` `api/comments/:commentId`

