Endpoints to access:

# Posts
* URL: ://service/allposts/
* GET: retrieve the list of posts on the server
* POST: update and add to list of posts
Example query: GET : //service/allposts/?format=api
Returns JSON of all the posts on the server correctly formatted

* Example:
```
      {
         "type": "post",
         "id": 1,
         "title": "test",
         "content": "test",
         "image": null,
         "published": "2021-12-05T14:22:02.374468-07:00",
         "author": {
             "username": "admin",
             "email": "admin@admin.ca",
             "first_name": "",
             "last_name": "",
             "type": "author",
             "id": "https://cmput404-socialdist-project.herokuapp.com/author/1",
             "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
             "host": "https://cmput404-socialdist-project.herokuapp.com/",
             "displayName": "admin_user",
             "github": "",
             "bio": "bio for admin",
             "profileImage": "/media/profile_picture/default_picture.png",
             "user": 1
         },
         "shared_user": null,
         "shared_on": null,
         "privacy": "PUBLIC",
         "contentType": "text/plain"
     },

```

* URL: https://cmput404-socialdist-project.herokuapp.com/post/create_new_post
* POST: add a post to the server. Auto added to feed



* URL: //post/get_posts_from_user/<str:username>
* GET: get all the posts from a particular user.
```
{
         "type": "post",
         "id": 1,
         "title": "test",
         "content": "test",
         "image": null,
         "published": "2021-12-05T14:22:02.374468-07:00",
         "author": {
             "username": "admin",
             "email": "admin@admin.ca",
             "first_name": "",
             "last_name": "",
             "type": "author",
             "id": "https://cmput404-socialdist-project.herokuapp.com/author/1",
             "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
             "host": "https://cmput404-socialdist-project.herokuapp.com/",
             "displayName": "admin_user",
             "github": "",
             "bio": "bio for admin",
             "profileImage": "/media/profile_picture/default_picture.png",
             "user": 1
         },
         "shared_user": null,
         "shared_on": null,
         "privacy": "PUBLIC",
         "contentType": "text/plain"
     },
{
        "type": "post",
        "id": 1,
        "title": "PushEvent",
        "text": "2021-12-03T06:26:37Z PushEvent 2021fallCMPUT404 2021fallCMPUT404/group-cmput404-project",
        "image": null,
        "pub_date": "2021-12-03T15:43:49.104331-07:00",
        "author": {
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        },
        "shared_user": null,
        "shared_on": null,
        "privacy": 0,
        "contentType": "text/plain"
    }



```


* URL: https://cmput404-socialdist-project.herokuapp.com/post/manage_user_post/<str:username>
* POST: add a post to a particular user with provided username.
* DELETE: delete all the post under the user with the provided username.


* URL: https://cmput404-socialdist-project.herokuapp.com/post/request_post/<int:id>
* GET: get a post with provided post id.

* Example:
```
{
         "type": "post",
         "id": 1,
         "title": "test",
         "content": "test",
         "image": null,
         "published": "2021-12-05T14:22:02.374468-07:00",
         "author": {
             "username": "admin",
             "email": "admin@admin.ca",
             "first_name": "",
             "last_name": "",
             "type": "author",
             "id": "https://cmput404-socialdist-project.herokuapp.com/author/1",
             "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
             "host": "https://cmput404-socialdist-project.herokuapp.com/",
             "displayName": "admin_user",
             "github": "",
             "bio": "bio for admin",
             "profileImage": "/media/profile_picture/default_picture.png",
             "user": 1
         },
         "shared_user": null,
         "shared_on": null,
         "privacy": "PUBLIC",
         "contentType": "text/plain"
     }

```

* URL: https://cmput404-socialdist-project.herokuapp.com/post/crud_post/<int:id>
* PUT: replace the post with provided id.
* DELETE: delete the post with the provided id.


* URL: https://cmput404-socialdist-project.herokuapp.com/post/get_comments_from_post/<int:post_id>
* GET: get all the comments under the post with provided post id.
* Example:

```
{
        "type": "comment",
        "author": {
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        },
        "post": 1,
        "comment_body": "This is a comment",
        "comment_created": "2021-12-03T15:44:06.662015-07:00",
        "like": [
            1
        ],
        "id": "466b2714-35a9-44b5-98f2-30d4d7eb5d25"
    }
```


* URL: https://cmput404-socialdist-project.herokuapp.com/post/manage_post_comment/<int:post_id>
* POST: post a comment under the post with provided post id.
* DELETE: delete all the comments under that post with provided post id.

* URL: https://cmput404-socialdist-project.herokuapp.com/post/request_comment/<int:comment_id>
* GET: get a comment with provided comment id.
* Example:
```
{
        "type": "comment",
        "author": {
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        },
        "post": 1,
        "comment_body": "This is a comment",
        "comment_created": "2021-12-03T15:44:06.662015-07:00",
        "like": [
            1
        ],
        "id": "466b2714-35a9-44b5-98f2-30d4d7eb5d25"
    }

```

* URL: https://cmput404-socialdist-project.herokuapp.com/post/crud_comment/<int:comment_id>
* PUT: replace the comment with the provided comment id.
* DELETE: delete the comment with the provide comment id.


* URL: https://cmput404-socialdist-project.herokuapp.com/post/get_likes_from_post/<int:post_id>
* GET: get all the like under a particular post with provided post id.
* Example:

```
{
        "type": "like",
        "user": {
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        },
        "liked_object": "post/PushEvent/comments/15ba83fc-b52c-497a-aa11-fbd65bcda967",
        "object": "https://cmput404-socialdist-project.herokuapp.com/author/1/post/1",
        "@context": "https://cmput404-socialdist-project.herokuapp.com/post/feed",
        "summary": "1 Likes your post"
    }

```


* URL: https://cmput404-socialdist-project.herokuapp.com/post/manage_post_like/<int:post_id>
* POST: add a like to the post with provided post id.
* DELETE: delete all the likes under the post with provided post id.

* URL: https://cmput404-socialdist-project.herokuapp.com/post/request_like/<int:like_id>
* GET: get a like with provided like id.
* Example:

```
{
        "type": "like",
        "user": {
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        },
        "liked_object": "post/PushEvent/comments/15ba83fc-b52c-497a-aa11-fbd65bcda967",
        "object": "https://cmput404-socialdist-project.herokuapp.com/author/1/post/1",
        "@context": "https://cmput404-socialdist-project.herokuapp.com/post/feed",
        "summary": "1 Likes your post"
    }

```


* URL: https://cmput404-socialdist-project.herokuapp.com/post/crud_like/<int:like_id>
* PUT: replace the like under a post with provided like id.
* DELETE: delete the like with provided like id.


# Authors
* URL: https://cmput404-socialdist-project.herokuapp.com/authors/
* GET: retrieve users on the server
* POST: add or update a user
* DELETE: Delete a user
* Example:
```
{
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        }
```

* URL: https://cmput404-socialdist-project.herokuapp.com/authors/userGet/<int:User_id>/
* GET: Retrieves a specific user
* Example:
```
{
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        }
```


* URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/
* POST: Updates a specific user profile


* URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/followers/
* GET: Retrieve a list of followers of user
* Example:
```
[{
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        }]
```


* URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/following/
* GET: Retrieve a list the user is following
* Example:
```
[{
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        }]
```


* URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/get-followers/<int:Foreign_id>/
* GET: Retrieves if the foreign_id user is following user
* Example:
```
{
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        }
```


* URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/followers/<int:Foreign_id>/
* PUT: Foreign_id user will start following user_id user
* DELETE: Foreign_id user will stop following user_id user


* URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/posts/<int:post_id>/comments
* GET: Retrieves a list of comments of a specific post from the specified post author
* PUT: Puts a comment on the specified post (Not implemented yet)
* Example:
```
{
            "username": "1",
            "email": "1@ualberta.ca",
            "first_name": "1",
            "last_name": "1",
            "type": "author",
            "id": 1,
            "url": "https://cmput404-socialdist-project.herokuapp.com/author/1",
            "host": "https://cmput404-socialdist-project.herokuapp.com/",
            "displayName": "1",
            "github": "JohnChen97",
            "bio": "1",
            "profileImage": "/media/profile_picture/default_picture.png",
            "user": 1
        }
```


# Likes


# Comments


