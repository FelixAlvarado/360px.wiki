Schema Information

# **Users**
| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| Id                | Integer   | Primary key, not null     |
| Username          | String    | Unique, not null, indexed |
| password_digest   | String    | not null                  |
| session_token     | String    | not null                  |
| profile_url       | String    | not null                  |
| cover_url         | String    | not null                  |
| new_notifications | Boolean   | not null                  |
| Description       | String    |                           |


# **Pictures**
| Column Name          | Data Type | Details               |
|----------------------|-----------|-----------------------|
| id                   | integer   | Primary key, not null |
| title                | string    |                       |
| image_url            | string    | Null false            |
| uploader_id          | integer   | not null              |
| uploader_username    | string    | not null              |
| uploader_profile_url | string    | not null              |


# **Notifications**
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | integer   | Primary key, not null |
| user_id      | integer   | nut null, indexed     |
| initiator_id | integer   | not null              |
| message      | string    | not null, indexed     |


# **Follows**

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| leader_id   | integer   | not null, indexed     |
| follower_id | integer   | indexed, not null     |

# **Feeds**

[[https://s15.postimg.cc/737oc89m3/feeds.png]]

Please note that the notifications and trending/fresh feeds are part of the bonuses that I specified in the MVP list. I will not work on these until the core MVP list is completed.