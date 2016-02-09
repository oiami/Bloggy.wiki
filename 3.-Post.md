# Post
User can view post data, create a new post, update and delete post under specific blog.
## GET /blogs/:id/posts/{id}

`http://82.196.6.142:5000/blogs/:blog_id/posts/{id}`

### Parameters

|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|blog_id      |Yes       |Specific ID of the blog get all of the posts from|
|post_id      |No        |ID of the post in the specific blog |

### Example
#### Request
```perl
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $ua = LWP::UserAgent->new;

my $response = $ua->request(GET 'http://82.196.6.142:5000/blogs/1/posts');
```
#### Response
```sh
[
    {
        content: "These are ingredients of Beef Steak",
        id: 2,
        title: "Beef Steak",
        blog: 1
    },
    {
        content: "These are ingredients of Chicken Ramen",
        id: 3,
        title: "Chicken Ramen",
        blog: 1
    }
]
```
If ID of the post is provided
```perl
{
    content: "These are ingredients of Chicken Ramen",
    id: 3,
    title: "Chicken Ramen",
    blog: 1
}
```
## POST /blogs/:blog_id/posts
Creates a new post under specific blog ID.
### Parameters
|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|username     |Yes       |Username     |
|password     |Yes       |Password     |
|blog_id      |Yes       |ID of the blog that needs to create post|
|post         |Yes       |Post data contains title and content of the post|

### Example
#### Request
```perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $postdata =  {
    post => { 
        title    => 'Chicken Ramen',
        Content  => 'These are ingredients of Chicken Ramen',
    },
    username => 'anna456',
    password => 'soqyovlk'
};

my $json_data = to_json($postdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(POST 'http://82.196.6.142:5000/blogs/1/posts',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$postdata->{username} . $postdata->{password}, 
);
```
#### Response
```sh
{
    "message":"Post data is valid and created"
}
```
## PUT /blogs/:blog_id/posts/:post_id
Update a blog data
### Parameters
|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|blog_id      |Yes       | ID of blog which a post needs to be updated|
|post_id      |Yes       | ID of the post which needs to be update |
|username     |Yes       | Username for verification          |
|password     |Yes       | Password for verification          |
|post         |Yes       | Post data in a hash reference or JSON object which contain new post's data to update contains title and content|

### Example
#### Request
``` perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $new_postdata = {
    username => 'anna456',
    password => 'soqyovlk', 
    post => {
        title   => 'Japanese Teriyaki Chicken',
        content => 'Soy sauce is one of ingredients',
    },
};

my $json_data = to_json($new_postdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(PUT 'http://82.196.6.142:5000/blogs/1/posts/3',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$new_postdata->{username} . $new_postdata->{password}, 
);
```
#### Response
```sh
{
    "message":"Post data is updated"
}
```

## DELETE /blogs/:blog_id/posts/:post_id
Delete a post data.
### Parameter
|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|blog_id      |Yes       |ID of blog which post needs to be removed |
|post_id      |Yes       |ID of post which needs to be removed  |
|username     |Yes       |Username for verification |
|password     |Yes       |Password for verification |
### Request

```perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $userdata = {
    username => 'anna456',
    password => 'soqyovlk',
};

my $json_data = to_json($userdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(DELETE 'http://82.196.6.142:5000/blogs/1/posts/3',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$userdata->{username} . $userdata->{password}, 
);
```
#### Response
If deletion succeed, response code should be 204 without content. 

