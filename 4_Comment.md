# ​Comment
User can view comment of the post, give comments to a post, update and delete comment under the post.
## GET /posts/:post_id/comments/{comment_id}
View all or a specific comment on the post.
`http://82.196.6.142:5000/posts/:post_id/comments/{comment_id}`

### Parameters

|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|post_id      |Yes       |Specific ID of the post to get all of the comment from|
|comment_id   |No        |ID of the comment that want to view the content |

### Example
#### Request
```perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $ua = LWP::UserAgent->new;

my $response = $ua->request(GET 'http://82.196.6.142:5000/posts/1/comments');

```
#### Response
```sh
[
    {
        content: "What a beautiful country.",
        post: 1,
        id: 1,
        author: 2
    },
    {
        content: "I enjoyed it a lot.",
        post: 1,
        id: 2,
        author: 1
    }
]
```
If ID of the comment is provided
```perl
{
    content: "I enjoyed it a lot.",
    post: 1,
    id: 2,
    author: 1
}
```
## POST /posts/:post_id/comments
Creates a new comment under a post.
### Parameters
|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|post_id      |Yes       |ID of the post that needs to give a comment|
|comment      |Yes       |Comment to the post in a hash reference or JSON object which contains content of the comment|
|username     |Yes       |Username     |
|password     |Yes       |Password     |

### Example
#### Request
```perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $commentdata =  {
    comment  => { 
        content => 'This looks tasty!',
    },
    username => 'claus123',
    password => 'newpass456'
};

my $json_data = to_json($commentdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(POST 'http://82.196.6.142:5000/posts/2/comments',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$commentdata->{username} . $commentdata->{password}, 
);
```
#### Response
```sh
{
    "message":"Comment data is valid and created"
}
```
## PUT /posts/:post_id/comments/:comment_id
Edits a comment on a post.
### Parameters
|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|post_id      |Yes       | ID of post which a comment needs to be edited|
|comment_id   |Yes       | ID of the comment which needs to be edited |
|username     |Yes       | Username for verification          |
|password     |Yes       | Password for verification          |
|comment      |Yes       | Comment data in a hash reference or JSON object which contains new comment's data to update|

### Example
#### Request
``` perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $new_comment = {
    username => 'claus123',
    password => 'newpass456', 
    comment => {
        content => 'This looks super tasty!',
    },
};

my $json_data = to_json($new_comment);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(PUT 'http://82.196.6.142:5000/posts/2/comments/3',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$new_comment->{username} . $new_comment->{password}, 
);
```
#### Response
```sh
{
    "message":"Comment data is updated"
}
```

## DELETE /posts/:post_id/comment/:comment_id
Delete a comment data.
### Parameter
|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|post_id      |Yes       |ID of post which comment needs to be removed |
|comment_id   |Yes       |ID of comment which needs to be removed  |
|username     |Yes       |Username for verification |
|password     |Yes       |Password for verification |
### Request

```perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $userdata = {
    username => 'claus123',
    password => 'newpass456',
};

my $json_data = to_json($userdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(DELETE 'http://82.196.6.142:5000/posts/2/comments/3',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$userdata->{username} . $userdata->{password}, 
);
```
#### Response
If deletion succeed, response code should be 204 without content. 
