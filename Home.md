# REST API flow chart

***

# Home
1. before login
* /m - get

2. after login
* /afm - get

***

# Register
1. Register Page
* /users/register - get

2. Register Handle
* /users/register - post 

{ name: 'user_name',
  email: 'user_email',
  password: '123123',
  password2: '123123' }

***

# login
1. Login Page
* /users/login - get

2. Login Handle
* /users/login - post

{ name: 'user_name',
  email: 'user_email',
  password: '123123',
  date: 'Date.now' }

***
