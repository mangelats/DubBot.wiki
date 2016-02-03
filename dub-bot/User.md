# User
`User` is an object that represents a user.

## Properties
#### `username`
User's username in chat.

#### `name`
User's display name. Maybe an empty string.

## Functions
#### `kick()`
Kicks the user out of the room.

#### `mute(time)`
Mutes the user for `time` minutes. If `time` is zero (0) or undefined, then it will ban it undefinetly.

#### `unmute()`
Unmutes this user.

#### `ban(time)`
Bans the user for `time` minutes. If `time` is zero (0) or undefined, then it will ban it undefinetly.

#### `unban()`
Unbans this user.


## Implicit convertion
This object can be implitly converted to a string which will be its username.