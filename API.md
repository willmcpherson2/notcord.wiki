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
"my_group"
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"GroupAlreadyExists"` if a group with the specified name already exists.

`"Ok"` if the group was successfully created.

Side-effects:

Adds a group to the `groups` table, where the `name` of the group is the name
supplied in the JSON request. The logged-in user will be added to the group as
an admin.

---

### Add User To Group

URL:

`/add_user_to_group`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "username": "bob",
    "group_name": "my_group"
}
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"GroupDoesNotExist"` if the group name does not exist.

`"PermissionDenied"` if the logged-in user is not the admin of the specified group.

`"UserDoesNotExist"` if the username does not exist.

`"UserAlreadyInGroup"` if the user is already in the group.

`"Ok"` if the user was successfully added to the group.

Side-effects:

Adds the user to the group as a non-admin.

---

### Get Users In Group

URL:

`/get_users_in_group`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
"my_group"
```

Response Content-Type:

`application/json`

Response body:

`"GroupDoesNotExist"` if the group name does not exist.

`["bob", "rob", "alice"]` if the group exists.

---

### Add Channel To Group

URL:

`/add_channel_to_group`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "channel_name": "my_channel",
    "group_name": "my_group"
}
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"GroupDoesNotExist"` if the group name does not exist.

`"PermissionDenied"` if the logged-in user is not the admin of the specified group.

`"ChannelAlreadyExists"` if the channel in the group already exists.

`"Ok"` if the channel was successfully created.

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
username TEXT NOT NULL UNIQUE
password_hash TEXT NOT NULL
avatar BLOB NOT NULL
```

### groups

```
name TEXT NOT NULL UNIQUE
```

### group\_members

```
user_id INTEGER NOT NULL
group_id INTEGER NOT NULL
is_admin INTEGER NOT NULL
PRIMARY KEY (user_id, group_id)
FOREIGN KEY (user_id) REFERENCES users (ROWID) ON DELETE CASCADE
FOREIGN KEY (group_id) REFERENCES groups (ROWID) ON DELETE CASCADE
```
