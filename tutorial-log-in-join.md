# Log in and join a room
## Before logging in
Before we log in we need to add the library. This is done by requiring the package:
```js
const DubBot = require('dub-bot');
```
Because we won't modify the DubBot class, we make it constant.

## Log in
Now that we have the DubBot class we can log in. We do so let's add this to our file:
```js
var bot = new DubBot('username', 'password');
```
Obviously change `username` and `password` to your bot's account and its password.

## Log in as a guest
It is also possible to log in as a guest. If you do so, you'll reduce greatly what can you do (like happens in the web). Here how it's done (don't add this to the file):
```js
var bot = new DubBot();
```

## Join a room
Now that we have a DubBot object, we can join a room:
```js
var room = bot.join('room');
```
`room` is the url of the room (the part after `https://www.dubtrack.fm/join/`, in this case it would be `https://www.dubtrack.fm/join/room`).

## Current file
So right now our file should like like this:
```js
'use strict'; //not required

const DubBot = require('dub-bot');

var bot = DubBot('username', 'password');
var room = bot.join('room');
```

#### [Next: Listening the chat](https://github.com/copying/DubBot/wiki/tutorial-chat)