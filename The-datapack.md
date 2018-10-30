# The blckbeats datapack

blckbeats is a datapack aimed at managing music and sounds for minecraft multiplayer, custom maps and for any other minecraft ingame content. The datapack uses player/server selected resourcepacks to play up to 20 different sounds/songs.

Download it [here](https://www.dropbox.com/s/rk0cy4j09oxkm46/blckbeats1.2.zip?dl=1).

## customizeable everything!

blckbeats relies on getting all data it need from the clientside/player side. This makes multiplayer servers able to use this datapack as an ingame music player with player selected music, not limited server side. However, servers which Do want to force sounds on their players can use world bound resourcepacks to make the player hear something specific.

# the UI

the user interface is a plain an simple chat interface which gives the player control about the datapack. It's useability can be disabled by any operator for all new players.

### track time
blckbeats displays the playtime in the actionbar by default. This can be disabled in the UI or by any operator.

### track info
by default blckbeats will display a track info before the next track, telling the player the name of the composer and the title of the track. This can be disabled in the UI or by any operator.

# features

## loop
The player or any object to have operator permissions is able to enable/disable tracks in the looping list. This list of looped tracks stores all info on which songs the player is supposed to hear in their loop.
## loop direction
The loop direction defines which track in the looping list blckbeats will play next. If you've got any ideas for extra Looping directions, be sure to tell me since they are easy to add and add alot to the datapack. The datapack handles this with different score values:
-1 = backward
 0 = shuffle
 1 = forward
### forward/backward
The forward and backward loop direction will play the next/previous track on the looping list. When reaching the end of the list, blckbeats will start again from the front.
### shuffle
The shuffle loop direction will randomly play a song which is on the looping list.

## global tracktimes
To ease setting up the datapack for the player, a server can save 3 sets of tracktimes for the player to load in one click. Aditionally there is a function for setting up the tracktimes for the official blckbeats soundpack, which can be altered to contain other tracktimes.