# Asynchronous calls (what may and what won't break the bot)
As you've seen, the code we're making uses a lot of functions as parameters. This is because instead of waiting to a function or opperation to be done, we add where does it has to call back when it finishes. This allows us to trigger more operations while waiting for the result. It is specially effective in requests to the server. Instead of waiting the entire time, we already sent more request or added more features.

This makes the code more efficient but also may complicate it. You have to be carefull what do you use. Here what can/cannot do with Room and DubBot:

## DubBot
When you call the DubBot's contructor, it actually requests the server if the username and password are correct. While this happens, we want to be able to do more things.

We can register DubBot events and call `.join(room)`. The first one is abvious since having an event doesn't effect how the bot is working. The second one is because it has specifically programmed to have this feature. This what is called a promise. Right now the bot isn't even connecting to the room (it has waits to log in) but we want to do more things while waiting. So DubBot returns us a Room object that promisses us that will be a room (unless some error happens).

## Room
We can add events and commands to that room while waiting to log in and the room to connect.

Remember no to send messages to the room whithout be sure you joined (use `join` event).

## Summary
Outside the callbacks only register events, "join" rooms and make commands. Anything else may result in an error.

#### [Next: Implicit conversation](https://github.com/copying/DubBot/wiki/tutorial-implicit-conversation)