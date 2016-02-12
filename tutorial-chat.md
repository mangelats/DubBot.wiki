# Listening the chat
## Events
This library uses the `events` package. DubBot and Room have multiple events whichs can be listened.

To listen an event the `.on` method is used.

## On log in event
This DubBot event is triggered after the bot has succesfully logged in.
```js
bot.on('log-in', function() {
    console.log("Logged in succesfully as " + bot);
});
```
Here bot will bacame the username of out bot. This is an implicit conversion which will be convered in a later page.

## On connected event
This Room event is triggered after it connected to the desired room successfully.
```js
room.on('connect', function() {
    console.log("Connected to " + room);
});
```

## On chat message event
This Room event is triggered after some user sends a message in the room chat (except if you are the onse who sent it).
```js
room.on('chat-message', function(message) {
    console.log(message.user + ": " + message);
});
```

## On song change event
This Room is triggered when a new video/song plays to the room. This includes if the previous song is skipped.
```js
room.on('song-change', function(song){
    song.getLink(function(url){
        console.log("Current song: " + song);
        console.log("Link: " + url);
    });
});
```
Here we also can see that we use `getLink` which requests the server to know the permanent link of the song.

## What we added in this page
```js
//this follows the last page

bot.on('log-in', function() {
    console.log("Logged in succesfully as " + bot);
});
room.on('connect', function() {
    console.log("Connected to " + room);
});
room.on('chat-message', function(message) {
    console.log(message.user + ": " + message);
});
room.on('song-change', function(song){
    song.getLink(function(url){
        console.log("Current song: " + song);
        console.log("Link: " + url);
    });
});
```
Now you can already join a room and see what people is saying. I recommend to make the following test:
 - Connect with the bot account to its test room.
 - Join the room with your main account (using a browser)
 - Say something in the room chat

#### [Next: Send messages to the room](https://github.com/copying/DubBot/wiki/tutorial-say)