# Blog User
## GET users base URL
`http://82.196.6.142:5000/users/{user_id}`

## POST /users
Create user data
## PUT /users/:id
Update user data
``` perl
use JSON;
use HTTP::Request::Common qw/GET POST PUT DELETE/;
use LWP::UserAgent;
use Data::Dumper;

my $new_userdata = {
    username  => 'username',
    password  => 'password',
    user => {
        firstname => 'Foo',
        lastname  => 'Bar',
        email     => 'user123@example.com',
        username  => 'username',
        password  => 'newpass'
    }
};

my $json_data = to_json($new_userdata);

my $ua = LWP::UserAgent->new;

my $response = $ua->request(PUT 'http://82.196.6.142:5000/users/1',
    'Content_Type'  => 'application/json',
    'Content'       => $json_data,
    'Authorization' => 'Basic '.$new_userdata->{username} . $new_userdata->{password}, 
);

print Dumper($response);
```
## DELETE /users/:id
Delete user data


