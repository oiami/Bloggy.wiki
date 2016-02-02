# Introduction to Bloggy API.

Bloggy API is an API application provide Blog application data.

## Base URL
`http://82.196.6.142:5000/`

## Authentication

The API required authentication by sending a username and password on 'Authorization' field on header.

`$response = $ua->request(PUT 'http://82.196.6.142:5000/users/:user_id',
    'Content_Type' => 'application/json',
    'Content' => $json_data,
    'Authorization' => 'Basic '.$new_userdata->{username} . $new_userdata->{password}, 
);`

## Get convenient URLs
* [/users/{user_id}](http://82.196.6.142:5000/users)
* [/blogs/{blog_id}](http://82.196.6.142:5000/blogs)
* [/blogs/:blog_id/posts/{post_id}](http://82.196.6.142:5000/blogs/2/posts)
* [/posts/:post_id/comments/{comment_id}](http://82.196.6.142:5000/posts/1/comments)