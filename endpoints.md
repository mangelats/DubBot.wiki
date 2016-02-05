# Endpoints
## Account
 - Log in: `POST /auth/dubtrack`
 - Log out: `POST /auth/logout`
 - Your basic info: `GET /auth/session`

## User
 - Info: `GET /user/{userid|username}`
 - Image: `GET /user/{userid}/image` and `GET /user/{userid}/image/large`
 - Following `GET /user/{userid}/following`
 - Follow `POST /user/{userid}/following`
 - Unfollow `DELETE /user/{userid}/following`
 - Followers `GET /user/{userid}/follows`

## User playlist
 - Details `GET /playlist`
 - Make new `POST /playlist`
 - Delete `DELETE /playlist/{playlistid}`
 - Songs `GET /playlist/{playlistid}/songs`
 - Add song `POST /playlist/{playlistid}/songs`
 - Remove song `REMOVE /playlist/{playlistid}/songs/{songid}`

## Room
 - Global aviable list: `GET /room`
 - Create room: `POST /room`
 - Room details `GET /room/{roomid|roomUrl}`
 - Room users `GET /room/{roomid}/users`
 - Join room  - (use PubNub)
 - Leave room `DELETE /room/{roomid}/users`
 - Send chat message `POST /chat/{roomid}`
 - Delete chat message `DELETE /chat/{roomid}/{messageid}`

## Room moderation
 - Kick user `POST chat/kick/{roomid}/user/{userid}`
 - Mute user `POST chat/mute/{roomid}/user/{userid}`
 - Unmute user `DELETE chat/mute/{roomid}/user/{userid}`
 - Ban user `POST chat/ban/{roomid}/user/{userid}`
 - Unban user `DELETE chat/ban/{roomid}/user/{userid}`
 - Set user role `/chat/{roleid}/{roomid}/user/{userid}`

## Room queue
 - Skip song `chat/skip/{roomid}/{songid}`

## Room user's queue (aka room playlist)
 - Get queue `GET room/{roomid}/playlist`
 - Get queue with details `GET room/{roomid}/playlist/details`


## Song
 - Search `GET /song`
 - Details `GET song/{songid|songfkid}`

## Private Messages
 - Open chats `GET /message`
 - Chat messages `GET/message/{chatid}`
 - Last message `GET/message/{chatid}/read`

## Miscellanious
 - Remake connection `/new`