# Making direct calls to the API
Sometimes you are willing to use a feature that Dubtrack has and for some reason it is supported by the main classes of this library (or at least not at the moment). This library allows you to use the functions (used by the library) that directly connect to the server.

Let's take a look at the example file:
```js
//direct connection.js
const DubBot = require('dub-bot');

//log in to be able to make the calls
var bot = new DubBot('username', 'password');

//Be sure we are connected
bot.on('connect', function(){
    bot.protocol.playlist.list(function(data){
        //Here data is an array of playlists with some information of all of them
        console.log("Number of playlist you have: " + data.length);
    });
});
```
This example file logs in as a user and prints how many playlists this user has.

All the calls start with `bot.protocol` but there are subobjects.

Be carefull with the data argument. It's the raw data returned by the server.