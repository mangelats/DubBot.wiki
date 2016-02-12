# Send messages to a room
Now that we know how to listen to the events in a room let's communicate with the people in that room.
```js
//this edits some previous code
room.on('song-change', function(song){
    song.getLink(function(url){
        room.say("Now playing: " + song);
        room.say("Link: " + url);
    });
});
```
We can send a message using `room.say(message)`. It is worth mentioning that the maximum length of a message is 255 characters and that to make different lines, you must send multiple messages.

#### [Next: Commands](https://github.com/copying/DubBot/wiki/tutorial-commands)