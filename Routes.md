# **Frontend Routes**

* /login
* /signup
* /feed - newfeed of photos from followers
* /users/:id - user profile 
* /users/:edit - updating profile photo, cover photo, or user description
* /photos/:id - photo show 
* /photos/new - uploading a new photo 
* /discover - discover pages with photos from other users, or things that wouldn't be on newfeed

# **API Endpoints**

# Users
* POST api/users - creates user
* PATCH api/user/:id - updates user info
* GET api/user/:id - gets user info

# Photos 
* POST api/photos - creates photo
* GET api/photos/:user_id - gets  all of a users photos they have posted
* GET api/photo/:id - gets a photo based on id
 
# Notifications 
* GET api/notifications - gets all notifications for the current user
* POST api/notifications - posts new notifications to modal

# Feeds 
* GET api/feeds - gets feed data for the different pages based on current user

Please note that the notifications and trending/fresh feeds are part of the bonuses that I specified in the MVP list. I will not work on these until the core MVP list is completed.