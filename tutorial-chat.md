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

## Asynchronous calls (what may and what won't break the bot)
As you've seen, the code we're making uses a lot of functions as parameters. This is because instead of waiting to a function or opperation to be done, we add where does it has to call back when it finishes. This allows us to trigger more operations while waiting for the result. It is specially effective in requests to the server. Instead of waiting the entire time, we already sent more request or added more features.

This makes the code more efficient but also may complicate it. You have to be carefull what do you use. Here what can/cannot do with Room and DubBot:

#### DubBot
When you call the DubBot's contructor, it actually requests the server if the username and password are correct. While this happens, we want to be able to do more things.

We can register DubBot events and call `.join(room)`. The first one is abvious since having an event doesn't effect how the bot is working. The second one is because it has specifically programmed to have this feature. This what is called a promise. Right now the bot isn't even connecting to the room (it has waits to log in) but we want to do more things while waiting. So DubBot returns us a Room object that promisses us that will be a room (unless some error happens).

#### Room
We can add events and commands to that room while waiting to log in and the room to connect (we will talk about commands later on).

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