# API

## Server

The server takes requests and sends responses of different Content-Types
(usually JSON). Remember that HTTP requests can come from anywhere! You cannot
rely on client-side validation.

---

### Signup

URL:

`/signup`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "username": "bob",
    "password": "abc"
}
```

Response Content-Type:

`application/json`

Response body:

`"Ok"` or `"UserAlreadyExists"`

Side-effects:

Upon success, adds the username and password (as password\_hash) to the users
table.

---

### Login

URL:

`/login`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "username": "bob",
    "password": "abc"
}
```

Response Content-Type:

`application/json`

Response body:

`"Ok"` or `"UserDoesNotExist"`

Side-effects:

If the username and password (after hashing) match a row in the users table,
this request adds a cookie with the name `user_id` and value of the user's id
(ROWID).  This is a [private
cookie](https://api.rocket.rs/v0.4/rocket/http/enum.Cookies.html#private-cookies)
which cannot be manufactured or inspected.

---

### Set Avatar

URL:

`/set_avatar`

Method:

`POST`

Content-Type:

`image/png`

Body:

A PNG file. This is *not* validated.

Response Content-Type:

`application/json`

Response body:

`"Ok"` or `"NotLoggedIn"`

Side-effects:

If a user is logged in via cookies, this will update their avatar in the database.

---

### Get Avatar

URL:

`/get_avatar`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
"bob"
```

Response Content-Type:

`image/png`

Response body:

The specified user's avatar (which may be the default), or the default avatar if
the user doesn't exist. The returned image might not be a valid PNG, since the
server doesn't validate it.

---

### Add Group

URL:

`/add_group`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
"my\_group"
```

Response Content-Type:

`application/json`

Response body:

`"Ok"` or `"NotLoggedIn"`

Side-effects:

Adds a group to the `groups` table, where the `name` of the group is the name
supplied in the JSON request and the `admin_id` is the user ID of the logged-in
user.

---

### Using cURL

You can use cURL to send requests from the command line.

Send a POST request with some JSON:

```
curl -i -X POST -d '{"username": "bob", "password": "abc"}' http://localhost:8000/signup
```

Specifiy a cookies file:

```
curl -i -c cookies.txt -b cookies.txt -X POST -d '{"username": "bob", "password": "abc"}' http://localhost:8000/login
```

Send a GET request:

```
curl -i http://localhost:8000
```

## SQLite Tables

### users

```
username: TEXT NOT NULL
password_hash: TEXT NOT NULL
avatar: BLOB NOT NULL
```

### groups

```
name TEXT NOT NULL
admin_id INTEGER NOT NULL
FOREIGN KEY (admin_id) REFERENCES users (ROWID) ON DELETE CASCADE
```
