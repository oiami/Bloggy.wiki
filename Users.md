# Blog User
## GET users base URL
`http://82.196.6.142:5000/users/{user_id}`

|Parameter    |Required  | Description |
|-------------|:--------:|-------------|
|id           |No        |If user ID is provided, the specific user data will be return. Otherwise return all users' data in a list|

### Example
#### Request
#### Response
```sh
[
    {   
        firstname: "Claus",
        email: "claus@example.com",
        password: "newpass",
        id: 1,
        lastname: "Muller-Fischer",
        username: "claus123"
    },
    {
        firstname: "Fischer",
        email: "anna@examp.com",
        password: "soqyovlk",
        id: 2,
        lastname: "Anna",
        username: "anna456"
    }
]
```
OR (If ID provided)
```sh
{   
    firstname: "Claus",
    email: "claus@example.com",
    password: "newpass",
    id: 1,
    lastname: "Muller-Fischer",
    username: "claus123"
}
```

## POST /users
Create user data
### Example
#### Request
```perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $userdata = {
    username  => 'Ammy123',
    password  => 'PassWort',
    firstname => 'Ammy',
    lastname  => 'Muller',
    email     => 'ammy123@example.com',
};

my $json_data = to_json($userdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(POST 'http://82.196.6.142:5000/users',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$userdata->{username} . $userdata->{password}, 
);
```
#### Response
```sh
{
    "message":"Data is valid and created"
}
```
## PUT /users/:id
Update user data
``` perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;

my $new_userdata = {
    username  => 'claus123',
    password  => 'password',
    user => {
        firstname => 'Claus',
        lastname  => 'Muller-Fischer',
        email     => 'claus@example.com',
        username  => 'claus123',
        password  => 'newpassword456'
    }
};

my $json_data = to_json($new_userdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(PUT 'http://82.196.6.142:5000/users/1',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$new_userdata->{username} . $new_userdata->{password}, 
);
```
#### Responose
```sh
{
    "message":"User data is updated"
}
```

## DELETE /users/:id
Delete user data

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
