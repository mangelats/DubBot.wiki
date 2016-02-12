# Commands
## What are they
If you have a bot it is good to allow the users on that room to be able to make it do different things. For that porpuse the commands exist. They start with an exclamation mark (!) and represents an order. Here an example:
```
!info
```
In this case the command is `!info` which probably would show some information about the bot or the room.

To be triggered, the message must start by that word. This avoid triggering if somebody is talking about the command (and also improves performance).
```
@Somebody You can use !info to know the information
```

## Add command
Now we know what is a command. Let's add one:
```js
room.addCommand('!hello', function(args, message){
    room.say("@" + message.sender + " hello!");
});
```
Let's see what we did.

The first argument is the name of the command. It MUST start with an exclamation mark (!).

It is followed by the cooldown (in seconds) which is optional. It prevents to spam a single command or aplying it multiple times. A good example of the second one is a `!skip` command. If two people try to skip the same song at the same time they may end up skippind two songs. Adding an small cooldown it would avoid it. See the same code with five seconds of cooldown:
```js
room.addCommand('!hello', 5, function(args, message){
    room.say("@" + message.sender + " hello!");
});
```
The cooldown only deppends of the command.

Now let's take a look at the callback. It has two arguments: `args` and `message`.
 - `args` is the message splitted by the spaces. Really similar with how `argc` + `argv` work in a console using C.
 - `message` is the Message object. It's exactly the same like the `chat-message` event.

## Command and message event
Even if the command i executed, the `chat-message` event will be triggered.

#### [Next: Asynchromous](https://github.com/copying/DubBot/wiki/tutorial-asynchronous)