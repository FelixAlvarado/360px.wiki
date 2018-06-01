# **Frontend Routes**

* /login
* /signup
*/feed - newfeed of photos from followers
* /users/:id - user profile 
*/users/:edit - updating profile photo, cover photo, or user description
* /photos/:id - photo show 
* /photos/new - uploading a new photo 
* /discover - discover pages with photos from other users, or things that wouldn't be on newfeed

# **API Endpoints**

# Users
* POST api/users - creates user
* PATCH api/user/:id - updates user info

# Photos 
* POST api/photos - creates photo
* GET api/photos - gets  all photos for a particular user
* GET api/photo/:id - gets a photo based on id
 
# Notifications 
* GET api/notifications - gets all notifications for a particular user

# Feeds 
* GET api/feeds - gets feed data for the different pages for a particular user

