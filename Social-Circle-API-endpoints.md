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
GET: get all the comment under the post with provided post id.









Users:

Authors
URL: https://cmput404-socialdist-project.herokuapp.com/authors/
GET: retrieve users on the server
POST: add or update a user
DELETE: Delete a user 

