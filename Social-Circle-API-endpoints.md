Endpoints to access:

Posts
URL: https://cmput404-socialdist-project.herokuapp.com/post/request_post_list
GET: retrieve all Posts on the server in JSON

URL: https://cmput404-socialdist-project.herokuapp.com/post/create_new_post
POST: add a post without indicate the user.

URL: https://cmput404-socialdist-project.herokuapp.com/post/get_posts_from_user/<str:username>
GET: get all the posts from a particular user.

URL: https://cmput404-socialdist-project.herokuapp.com/post/manage_user_post/<str:username>
POST: add a post to a particular user with provided username.
DELETE: delete all the post under the user with the provided username.

URL: https://cmput404-socialdist-project.herokuapp.com/post/request_post/<int:id>
GET: get a post with provided post id.

URL: https://cmput404-socialdist-project.herokuapp.com/post/crud_post/<int:id>
PUT: replace the post with provided id.
DELETE: delete the post with the provided id.

URL: https://cmput404-socialdist-project.herokuapp.com/post/get_comments_from_post/<int:post_id>
GET: get all the comments under the post with provided post id.


URL: https://cmput404-socialdist-project.herokuapp.com/post/manage_post_comment/<int:post_id>
POST: post a comment under the post with provided post id.
DELETE: delete all the comments under that post with provided post id.

URL: https://cmput404-socialdist-project.herokuapp.com/post/request_comment/<int:comment_id>
GET: get a comment with provided comment id.

URL: https://cmput404-socialdist-project.herokuapp.com/post/crud_comment/<int:comment_id>
PUT: replace the comment with the provided comment id.
DELETE: delete the comment with the provide comment id.

URL: https://cmput404-socialdist-project.herokuapp.com/post/get_likes_from_post/<int:post_id>
GET: get all the like under a particular post with provided post id.

URL: https://cmput404-socialdist-project.herokuapp.com/post/manage_post_like/<int:post_id>
POST: add a like to the post with provided post id.
DELETE: delete all the likes under the post with provided post id.

URL: https://cmput404-socialdist-project.herokuapp.com/post/request_like/<int:like_id>
GET: get a like with provided like id.

URL: https://cmput404-socialdist-project.herokuapp.com/post/crud_like/<int:like_id>
PUT: replace the like under a post with provided like id.
DELETE: delete the like with provided like id.






Users:

Authors
URL: https://cmput404-socialdist-project.herokuapp.com/authors/
GET: retrieve users on the server
POST: add or update a user
DELETE: Delete a user


URL: https://cmput404-socialdist-project.herokuapp.com/authors/userGet/<int:User_id>/ \n
GET: Retrieves a specific user


URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/
POST: Updates a specific user profile


URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/followers/
GET: Retrieve a list of followers of user


URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/following/
GET: Retrieve a list the user is following


URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/get-followers/<int:Foreign_id>/
GET: Retrieves if the foreign_id user is following user


URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/followers/<int:Foreign_id>/
PUT: Foreign_id user will start following user_id user
DELETE: Foreign_id user will stop following user_id user


URL: https://cmput404-socialdist-project.herokuapp.com/authors/<int:User_id>/posts/<int:post_id>/comments
GET: Retrieves a list of comments of a specific post from the specified post author
PUT: Puts a comment on the specified post (Not implemented yet)




