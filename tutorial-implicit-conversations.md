# Implicit conversations
All the objects can be implicitly converted into string. This makes, from my point of view, a cleaner code.

The list is the following:
 - `DubBot` implicit converts to its username.
 - `Room` implicit converts to its name.
 - `Message` implicit converts to its content.
 - `User` implicit converts to its username.
 - `Conversation` implicit converts to its last message (this is the wierdest one).
 - `Song` implicit converts to the video/song's name.

Here an example using implicit conversion:
```js
room.on('chat-message', function(message){
    console.log(message.sender + ": " + message);
});
```
The same code can be accomplished without using them (working exactly the same way):
```js
room.on('chat-message', function(message){
    console.log(message.sender.username + ": " + message.content);
});
```

#### [Next: Making direct calls to the API](https://github.com/copying/DubBot/wiki/tutorial-api)