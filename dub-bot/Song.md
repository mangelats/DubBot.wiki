# Song

`Song` is an object that represents a song.

## Properties
#### `name`
It's the song title.

#### `permalink`
It's a permanent link to the song. (Still not implemented for SoundCloud)

## Functions
#### `skip()`
Skips this song (if it's being played).

#### `updub()`
Updubs the song (dubtrack points system).

#### `downdub()`
Downdubs the song (dubtrack points system).

## Implicit conversion
The song can be implicitly converted to string. It's value is the same as its name.