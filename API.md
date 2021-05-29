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

---
### Logout

URL:

`/logout`

Method:

`POST`

Content-Type:

`application/json`

Response Content-Type:

`application/json`

Response body:

`"Ok"` or `"NotLoggedIn"`

---

### Get Username

URL:

`/get_username`

Method:

`POST`

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"bob"` upon success.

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

### Is Group Admin

URL:

`/is_group_admin`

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

`"NotLoggedIn"` if there is no logged in user.

`"UserDoesNotExist"` if the sent user does not exist.

`"GroupDoesNotExist"` if the sent group does not exist.

`"UserNotInGroup"` if the sent user is not member of the specified group.

`"PermissionDenied"` if the logged-in user is not member of the specified group.

'true' if sent user is admin of specified group

'false' if sent user is not admin of specified group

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

---

### Invite User To Group

URL:

`/invite_user_to_group`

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

`"UserAlreadyInvited"` if the user already has a pending invite to the group.

`"Ok"` if the user was successfully invited to the group.

---

### Get Invites

URL:

`/get_invites`

Method:

`POST`

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`["group1", "group2"]` upon success.

---

### Process Group Invite

URL:

`/process_group_invite`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "group_name": "my_group",
    "response": true
}
```
the "response" is a boolean value that determine if request is accepted or declined

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"GroupDoesNotExist"` if the group doesn't exist.

`"InviteDoesNotExist"` if the user was not invited to the group.

`"Ok"` upon success.

---

### Remove User From Group

URL:

`/remove_user_from_group`

Method:

'POST'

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

`"PermissionDenied"` if the logged-in user is not the admin of the specified group and logged-in user is not attempting to delete themselves.

`"UserDoesNotExist"` if the username does not exist.

`"UserNotInGroup"` if the user is not already in group.

`"Ok"` if the user was successfully invited to the group.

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

`"NotLoggedIn"` if no user is logged in.

`"GroupDoesNotExist"` if the group name does not exist.

`"UserNotInGroup"` if the user is not in the group.

`["bob", "rob", "alice"]` if the group exists.

---

### Get Groups For User

URL:

`/get_groups_for_user`

Method:

`POST`

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`["my_group1", "my_group2"]` if the user is logged in.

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

### Remove Channel From Group

URL:

`/remove_channel_from_group`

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

`"ChannelDoesNotExists"` if the channel does not exists.

`"Ok"` if the channel was successfully created.

---

### Add User To Channel

URL:

`/add_user_to_channel`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "username": "bob",
    "group_name": "my_group",
    "channel_name": "my_channel"
}
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"GroupDoesNotExist"` if the group name does not exist.

`"PermissionDenied"` if the logged-in user is not the admin of the specified group.

`"ChannelDoesNotExist"` if the channel in the group does not exist.

`"UserDoesNotExist"` if the user does not exist.

`"UserNotInGroup"` if the user is not in the group where the channel is.

`"UserAlreadyInChannel"` if the user is already in the channel.

`"Ok"` if the channel was successfully created.

---

### Remove User From Channel

URL:

`/remove_user_from_channel`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "username": "bob",
    "group_name": "my_group",
    "channel_name": "my_channel"
}
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"GroupDoesNotExist"` if the group name does not exist.

`"PermissionDenied"` if the logged-in user is not the admin of the specified group.

`"ChannelDoesNotExist"` if the channel in the group does not exist.

`"UserDoesNotExist"` if the user does not exist.

`"UserNotInGroup"` if the user is not in the group where the channel is.

`"UserNotInChannel"` if the user is not in the channel.

`"Ok"` if the channel was successfully created.

---

### Get Users In Channel

URL:

`/get_users_in_channel`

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

`"GroupDoesNotExist"` if the specified group doesn't exist.

`"UserNotInGroup"` if the user is not in the specified group.

`"ChannelDoesNotExist"` if the specified channel doesn't exists.

`"UserNotInChannel"` if the user is not in the specified channel.

`["bob", "rob", "alice"]` upon success.

---

### Get Channels In Group

URL:

`/get_channels_in_group`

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

`"GroupDoesNotExist"` if the specified group doesn't exist.

`"UserNotInGroup"` if the user is not in the specified group.

`["my_channel1", "my_channel2"]` upon success.

---

### Send Message

URL:

`/send_message`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "group_name": "group1",
    "channel_name": "channel1",
    "message": "hello"
}
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"GroupDoesNotExist"` if the group doesn't exist.

`"ChannelDoesNotExist"` if the channel doesn't exist.

`"UserNotInGroup"`if the user is not in the group.

`"UserNotInChannel"` if the user is not in the channel.

`"Ok"` upon success.

---

### Get Messages

URL:

`/get_messages`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "channel_name": "channel1",
    "group_name": "group1"
}
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"GroupDoesNotExist"` if the group doesn't exist.

`"UserNotInGroup"` if the user is not in the group.

`"ChannelDoesNotExist"` if the channel doesn't exist.

`"UserNotInChannel"` if the user is not in the channel.

```
[
    {
        "message": "hello",
        "time": "2021-04-24 08:14:36",
        "username": "bob"
    },
    {
        "message": "goodbye",
        "time": "2021-04-24 08:14:46",
        "username": "bob"
    }
]
```

...upon success. `time` is in UTC.

---

### Add Friend Request

URL:

`/add_friend_request`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
"bob"
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if not logged in.

`"UserDoesNotExist"` if the target user doesn't exist.

`"CannotBeOwnFriend"` if you attempt to send a friend request to yourself

`"InviteAlreadyExists"` if a friend request between you and the target user already exist in either direction.

`"FriendshipAlreadyExists"` if you are already friends with the target user

`"Ok"` upon success.

---

### Get Friend Requests

URL:

`/get_friend_requests`

Method:

`POST`

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`["username", "username"]` names of those user asking to be friends upon success.

---

### Process Friend Request

URL:

`/process_friend_request`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "username": "bob",
    "response": true
}
```
the "response" is a boolean value that determine if request is accepted or declined


Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if not logged in.

`"UserDoesNotExist"` if the target user doesn't exist.

`"InviteDoesNotExist"` if a friend request between you and the target user already exist in either direction.

`"Ok"` upon success.

---
### Delete Friendship

URL:

`/delete_friendship`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
"bob"
```


Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` user is not logged in.

`"Ok"` friendship deleted.

---

### Get Friends For User

URL:

`/get_friends_for_user`

Method:

`POST`

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`["friend1", "friend2"]` if the user is logged in.

---

### Send Friend Message

URL:

`/send_friend_message`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
{
    "friend": "friend_name",
    "message": "hello"
}
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"UserDoesNotExist"` if the friend does not exist.

`"FriendshipDoesntExist"` if you have no friends with that name.

`"Ok"` upon success.

---

### Get Friend Messages

URL:

`/get_friend_messages`

Method:

`POST`

Content-Type:

`application/json`

Body:

```
"my_friend_name"
```

Response Content-Type:

`application/json`

Response body:

`"NotLoggedIn"` if no user is logged in.

`"UserDoesNotExist"` if the group doesn't exist.

```
[
    {
        "message": "hello",
        "time": "2021-04-24 08:14:36",
        "username": "bob"
    },
    {
        "message": "goodbye",
        "time": "2021-04-24 08:14:46",
        "username": "bob"
    }
]
```

...upon success. `time` is in UTC.

---

### Get Users In Voice

URL:

`/get_users_in_voice`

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

```
["bob", "rob", "alice"]
```

If the group or channel don't exist, the array will be empty.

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
