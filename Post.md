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

my $response = $ua->request(GET 'http://82.196.6.142:5000/blogs');
```
#### Response
```sh
[
    {
        url: "cooking_world",
        id: 1,
        title: "Cooking World",
        author: 2
    },
    {
        url: "my_travel_experience",
        id: 2,
        title: "My Travel Experience",
        author: 1
    }
]
```