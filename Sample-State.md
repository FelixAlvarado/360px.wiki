{
   entities: {
   users:{
      1:{
         id:1,
         username: 'username1',
         profile_url: 'url',
         cover_url: 'url',
         followers: 6,
         affection: 50,
         followings: 4,
         new_notifications: true,
         description: 'cool'
        },
      2:{
         id:2,
         username: 'username2',
         profile_url: 'url',
         cover_url: 'url',
         followers: 97,
         affection: 90,
         followings: 7,
         new_notifications: false,
         description: 'creative'
        }
        },
   pictures:{
      1:{
         id:1,
         title: 'title1',
         likes: 7,
         image_url: 'url',
         comment_ids: [6,7,10],
         uploader_id: 4
        },
      2:{
         id:2,
         title: 'title2',
         likes: 8,
         image_url: 'url',
         comment_ids: [1,5,11],
         uploader_id: 8
        }
        },
   comments:{
      1:{
         id:1,
         author_id: 3,
         body: 'nice photo',
         picture_id: 4
        },
      2:{
         id:2,
         author_id: 8,
         body: 'beautiful',
         picture_id: 8
        }
        },
   notifications:{
      1:{
         id:1,
         user_id: 3,
         initiator_id: 6,
         action: 'felix followed you',
         object_id: 4,
         object_type: 'user'
        },
      2:{
         id:2,
         user_id: 6,
         initiator_id:9,
         action: 'felix liked your photo',
         object_id: 7,
         object_type: 'photo'
        }
        },
      errors: {
         login: ["Incorrect username or password"],
         signup: ["Both username and password must be filled out"],
       },
      }
}