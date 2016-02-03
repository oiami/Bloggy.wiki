# Blog
User can create a new blog, retrieve new data, update current blog and remove blog.
## GET /blogs
`http://82.196.6.142:5000/blogs/{id}`
### Parameters

|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|id           |No        |Return specific blog from the id given|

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
OR (If ID provided)
```sh
{
    url: "cooking_world",
    id: 1,
    title: "Cooking World",
    author: 2
}
```

## POST /blogs
Creates new new blog. A user must register and login to create a new blog, one user can create my blogs.
### Parameters
|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|username     |Yes       |Username     |
|password     |Yes       |Password     |
|blog         |Yes       |Blog data contains title and url|


### Example
#### Request
```perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $blogdata =  { 
    username  => 'anna456',
    password  => 'soqyovlk',
    blog => {
        title => 'How to write a good blog',
        url   => 'blogtutor'
    }
};

my $json_data = to_json($blogdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(POST 'http://82.196.6.142:5000/blogs',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$blogdata->{username} . $blogdata->{password}, 
);
```
#### Response
```sh
{
    "message":"Blog data is valid and created"
}
```
## PUT /blogs/:id
Update a blog data
### Parameters
|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|id           |Yes       | ID of blog that needs to be updated|
|username     |Yes       | username for verification          |
|password     |Yes       | password for verification          |
|user         |Yes       | user data in a hash reference or json object which contain new blog's data to update|

### Example
#### Request
``` perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $new_blogdata = {
    username => 'anna456',
    password => 'soqyovlk', 
    blog => {
        title => 'Super Easy Cooking Menu',
        url   => 'easycookingmenu',
    },
};

my $json_data = to_json($new_blogdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(PUT 'http://82.196.6.142:5000/blogs/1',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$new_blogdata->{username} . $new_blogdata->{password}, 
);
```
#### Response
```sh
{
    "message":"Blog data is updated"
}
```

## DELETE /blogs/:id
Delete a blog data
### Parameter
|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|id           |Yes       |ID of blog to be removed  |
|username     |Yes       |Username for verification |
|password     |Yes       |Password for verification |
### Request

```perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $userdata = {
    username  => 'Ammy123',
    password  => 'PassWort',
};

my $json_data = to_json($userdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(DELETE 'http://82.196.6.142:5000/users/5',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$userdata->{username} . $userdata->{password}, 
);

```
#### Response
If deletion succeed, response code should be 204 without content. 

