# Introduction to Bloggy API.

Bloggy API is an API application provide Blog application data.

## Base URL
`http://82.196.6.142:5000/`

## Authentication

The API required authentication by sending a username and password on 'Authorization' field on header.

```perl
 $response = $ua->request(PUT 'http://82.196.6.142:5000/users/:user_id',
     'Content_Type'  => 'application/json',
     'Content'       => $json_data,
     'Authorization' => 'Basic '.$username . $password,
 );
```

## Get convenient URLs
* [/users/{user_id}](http://82.196.6.142:5000/users)
* [/blogs/{blog_id}](http://82.196.6.142:5000/blogs)
* [/blogs/:blog_id/posts/{post_id}](http://82.196.6.142:5000/blogs/2/posts)
* [/posts/:post_id/comments/{comment_id}](http://82.196.6.142:5000/posts/1/comments)

## Response Code
Bloggy API returns these response code according to HTTP response codes with description of possible case that can result in that code.

|Code            | Description                 |
|:--------------:|-----------------------------|
| 200            |OK - Successful operation from GET method    |
| 201            |Created - Successful creation from POST method|
| 204            |No content - Successfully remove from DELETE method, so this will not return body|
| 400            |Bad Request - The request is malformed such as incorrect data type, missing required data and incorrect parameter.|
| 401            |Unauthorized - username and password are not provided or incorrect|
| 404            |Not Found - non-existent resource is requested|
| 500            |Server Error - problem from server side|

