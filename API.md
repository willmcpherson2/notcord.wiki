# API

## Server

The server takes requests and sends responses with JSON data. Remember that
HTTP requests can come from anywhere! You cannot rely on client-side
validation.

You can use cURL to send requests from the command line.

Send a POST request with some JSON:

```
curl -i -X POST -d '{"username": "bob", "password_hash": "4c01fb3a1"}' http://localhost:8000/signup
```

Send a GET request:

```
curl -i http://localhost:8000
```

### Signup

URL:

`/signup`

Method:

`POST`

JSON:

```
{
    "username": "bob",
    "password_hash": "4c01fb3a1"
}
```

Returns:

`"Ok"` or `"UserAlreadyExists"`

Side-effects:

Upon success, adds the username and password to the User table.

### Login

URL:

`/login`

Method:

`POST`

JSON:

```
{
    "username": "bob",
    "password_hash": "4c01fb3a1"
}
```

Returns:

`"Ok"` or `"UserDoesNotExist"`

Side-effects:

If the username and password match a row in the User table, this request adds a
cookie with the name `username` and value of the username. This is a [private
cookie](https://api.rocket.rs/v0.4/rocket/http/enum.Cookies.html#private-cookies)
which cannot be manufactured or inspected.

## SQLite Tables

### User

```
username: TEXT NOT NULL
password_hash: TEXT NOT NULL
```
