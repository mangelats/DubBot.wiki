# dub-bot introduction

dub-bot is a small API made to allow people to make bots with node js without having to go through the pain of handeling the connection.

This bot must be mod to call some functions (basically have permision for what you try to do). Otherwise it may crash.

## Install

To install simply open a command window and navegate to the folder of the project. Then use:
```
npm install dub-bot
```
This will install the package.

## Setting the basics

The bot is made by calling:
```js
var bot = require('dub-bot');
```

The bot needs to be started which is done by:
```js
bot.start('username', 'password', 'room', automaticReconnect);
```
Obviously change 'username', 'passwrod' and 'room' for the desired values.

Notice that room can be the url (the part after the /join/) or the ID (usually it's the first one).
Also thi last line is better if it's called after the bot has all the commands and events.

The last argument is Boolean and optional (the default is true). If it is true, in case that, some reason, the bot is disconnected from the room (usually because of bad connection to the server); it automatically tries to reconnect after 5 seconds (but then you shouldn't try to do it manually).


## Listening to events

`dub-bot` inherits the `events` package. And because of that, it follows its syntaxis (even though different arguments are passed depending of the event).

```js
bot.on('connected', funcion(){
    console.log("The bot logged in and connected to the room correctly!"); 
});
```
The existing events are the following:
 - `connected` Called after the bot logged in and connected correctly.
 - `disconnected` Called when the bot is disconnected from the pubnub room. You must not try to restart if the reconnection is automatic (true by deffault).
 - `chat-message` Called when a user sends a message to the chat. It has as unique argument a [Message](https://github.com/copying/dub-bot/wiki/Message) object. If it is a registred command, it won't be triggered.
 - `song-change` Called after a new song is being played. It has as unique argument a [Song](https://github.com/copying/dub-bot/wiki/Song) object.


## Adding commands

To add a command simply call:
```js
bot.addCommand(command_name, cooldown, func);
```

As you can see it has three (3) arguments:
 1. The name of the command (MUST start with an exclamation mark [!]).
 2. The cooldown for that specific command in seconds.
 3. The funcion that will be called if the command is triggered. Two (2) arguments will be sended when called: args (the different parts separed in spaces, really similar to the argc + argv of a main function in C/C++) and a Message object which contains extra information.

Here a possible example:
```js
// adding the '!ping' command without any cooldown
bot.addCommand('!ping', 0, function(args, message){
    bot.say("@" + message.sender + " !pong");
    // This will say through chat "@<username-of-who-sended-the-message> !pong"
});
```
The function `say` and the property `sender` are explained in the following part and at [Message](https://github.com/copying/dub-bot/wiki/Message) respectly.

It is also possible to assign the same function to multiple commands but they will have independent cooldown timers.
```js
function showInfo(){
    bot.say("Here is some information.");
}
bot.addCommand('!information', 10, showInfo);
bot.addCommand('!info', 10, showInfo);
```

## Sending a message to a room

To send a message simply use the `say` function. Be sure to be connected before sending anything.
```js
bot.on('connected', function(){
   bot.say("Hello everyone!"); 
});
```

## Current song that's being played

To get the current song use `currentSong` property. It is a [Song](https://github.com/copying/dub-bot/wiki/Song) object.
```js
bot.addCommand('!skip', 8, function(){
    bot.say("Skipping song.");
    bot.currentSong.skip(); 
});
```