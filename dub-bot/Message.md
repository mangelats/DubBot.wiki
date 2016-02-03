# Message
`Message` is an Object that represents a sended chat message.

## Properties
#### `time`
A `Date` object with the time it was sended.

#### `sender`
A [`User`](https://github.com/copying/dub-bot/wiki/User) object. It's the person who sent the message.

#### `content`
The message itself

## Functions
#### `delete()`
Removes the message from the chat.


## Implicit convertion
This object can be implitly converted to a string which will be its content.