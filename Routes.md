# **Frontend Routes**

* /login
* /signup
* /feed - newfeed of photos from followers
* /users/:id - user profile 
* /users/edit - updating profile photo, cover photo, or user description
* /photos/:id - photo show 
* /photos/new - uploading a new photo 

**Bonus**
* /discover - discover pages with photos from other users, or things that wouldn't be on newfeed

# **API Endpoints**

# Users
* POST api/users - creates user
* PATCH api/user/:id - updates user info
* GET api/user/:id - gets user info
* GET api/users/:user_id/photos - gets all photos that a user has posted

# Photos 
* POST api/photos - creates photo
* GET api/photo/:id - gets a photo based on id

# Notifications 
* GET api/notifications - gets all notifications for the current user
* POST api/notifications - posts new notifications to modal

# Feed 
* GET api/feeds - gets feed data home feed based on current user

Please note that the notifications and trending/fresh feeds are part of the bonuses that I specified in the MVP list. I will not work on these until the core MVP list is completed.