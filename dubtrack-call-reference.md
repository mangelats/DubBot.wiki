# Dubtrack.fm API Call Reference
Warning: This page is under construction. If it says TO TEST it means it hasn't been tested yet. If it says TO DO means that it has been tested but the part in question has not been written (usually, if not all, are big returned objects [still thinking how to add them]).

This is a reference of all the calls that can be done to `https://api.dubtrack.fm/` (yes, it's `https`. Don't forget the S).

## Account
#### Log in
`POST /auth/dubtrack`

Form:
 - `username`
 - `password`

*Note:* save the cookies generated (it contains the login token required in any other operation!)

#### Log out
`GET /auth/logout`

#### Get basic information about the logged in user
`GET /auth/session`

Returns:
 - `_id` Your user's id. Defines who are you.
 - `username` Your username




## User
#### Get user's information
`GET /user/{userid|username}`

Returns: TO DO
<details><summary>**[Big object]**</summary></details>

#### Get user's avatar
`GET /user/{userid}/image`

`GET /user/{userid}/image/large`

Redirects to the avatar file.

#### Get people which are followed by this user
`GET /user/{userid}/following`

Returns: TO DO

#### Follow user
`POST /user/{userid}/following`

#### Unfollow user
`DELETE /user/{userid}/following`

#### Get people that this user follows
`GET /user/{userid}/follows`

Returns: TO DO

#### Kick user
`POST chat/kick/{roomid}/user/{userid}`

Form:
 - `realTimeChannel` the PubNub chat channel
 - `message` optional message sent to the user kicked

#### Mute user
`POST chat/mute/{roomid}/user/{userid}`

Form:
 - `realTimeChannel` the PubNub chat channel

#### Unmute user
`DELETE chat/mute/{roomid}/user/{userid}`

Form:
 - `realTimeChannel` the PubNub chat channel

#### Ban user
`POST chat/ban/{roomid}/user/{userid}`

Form:
 - `realTimeChannel` the PubNub chat channel

#### Unban user
`DELETE chat/ban/{roomid}/user/{userid}`

Form:
 - `realTimeChannel` the PubNub chat channel





## Room
#### Get a list of aviable rooms.
`GET /room`

Returns: TO TEST

#### Create a room
`POST /room`

TO TEST

#### Get room's details
`GET /room/{roomid|roomUrl}`

This is also used to get the room id when having the room url (the part after dubtrack.fm/join/). To join a room it uses PubNub. More information [here] TO LINK

Returns: TO TEST


#### Get room's user list
`GET /room/{roomid}/users`

returns: TO DO

#### Leave the room
`DELETE /room/{roomid}/users`

This is done after leaving the PubNub channel.

#### Get current song
`GET /room/{roomid}/playlist/active`

Returns: TO TEST

#### Set the current song
`POST /room/{roomid}/playlist/active`

Form:
 - `fkid` ID fro youtube/soundcloud (the clear example is YouTube: the value after "watch?v=" or "youtu.be/")
 - `type` `youtube` or `sondcloud`

#### Get room's queue
`GET /user/session/room/{roomid}/queue`

TO TEST?


#### Send a message to the chat
`POST /chat/{roomid}`

Form:
 - `type` must be `chat-message`
 - `realTimeChannel` the PubNub's channel
 - `time` the current time
 - `message` message to send

#### Delete chat message
`DELETE /chat/{roomid}/{messageid}`









## Song
#### Search for a song
`GET /song`

Form:
 - `title`: Title to search.
 - `type`: `youtube` or `soundcloud`

Returns: TO TEST (not sure if it's a list or a single song)


#### Get a song details
`GET song/{songid|songfkid}`

Returns: TO DO

#### Vote a song (updub o downdub)
`POST /room/{roomid}/playlist/{songid}/dubs`

`POST /room/{roomid}/playlist/active/dubs` If current song (TO TEST)

Form:
 - `type` `updub` or `downdub`

#### Skip a song
`POST /chat/skip/{roomid}/{songid}`

Form:
 - `realTimeChannel` the PubNub chat channel









## Playlist
#### Get list of playlists
`GET /playlist`

Returns: TO DO

#### Make a new playlist
`POST /playlist`

Form:
 - `name` Playlist's name

#### Get playlist's songs
`GET /playlist/{playlistid}`

Returns: List of objects like the following: TO DO

#### Delete playlist
`DELETE /playlist/{playlistid}`

#### Add song to the playlist
`POST /playlist/{playlistid}/songs`

Form:
 - `fkid` ID fro youtube/soundcloud (the clear example is YouTube: the value after "watch?v=" or "youtu.be/")
 - `type` `youtube` or `sondcloud`

#### Remove a song from a playlist
`REMOVE /playlist/{playlistid}/songs/{songid}`