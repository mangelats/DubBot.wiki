# dub-bot Events
`dub-bot` has the following events:
 - `connected`
 - `disconnected`
 - `chat-message`
 - `song-change`

## `connected`

Called when correctly connected to the server.

It provides no extra information.


## `disconnected`

Called when you disconnect from the server.

It provides no extra information.

You shouldn't try to reconnect manually (you can have the `autoreconnect` option on, though).


## `chat-message`

Called when anybody talks in the room.

It provides a single extra argument: a `Message` object which contains all the information.


## `song-change`

Called when the song changes. It includes when the bot joins the room for the frist time.

It provides an extra argument: a `Song` object with all the information.