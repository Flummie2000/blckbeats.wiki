
***
# First thought, legal stuff
When creating a soundpack for blckbeats, i advise you to use music which you own the rights of. I **don't encourage any piracy or illegal distribution** of soundfiles. Always keep in mind who you're making your sondpack for/where you want to share it. Eventhough blckbeats gives the option to give credit to the creators, many licenses don't allow using the music outside platforms like YouTube.

# EZ start
blckbeats comes with an adjustable soundpack which already has all the folder management you need. Download it [here](https://www.dropbox.com/s/8w6ta1la1palsci/blckbeats%20frame.zip?dl=1).

# Which format, how?
blckbeats soundpacks are resourcepacks for minecraft which means that you will need to convert the soundfiles to the sound format minecraft uses: .ogg
To convert most sound formats to .ogg you can use a program like audacity by just exporting the sound file to .ogg

When converting from a video format to .ogg you will have to take multiple steps to do so. Finding a video-audio converter on the internet is quite easy, take one of your choice and then convert the audio file to .ogg with audacity.

# Where to put?
After you've converted the soundfiles to .ogg you can put them into the **sounds folder** (assets/minecraft/sounds/) of your soundpack. I recommend simplyfying their filename so ist easier to register them in the **sounds.json**.

## Registering sounds in **sounds.json**
For minecraft to Register your soundfiles as useable ingame sounds you will now have to add them in your soundpacks **sounds.json** (assets/minecraft/sounds.json).
To do this simply enter the soundfiles name in the "name":"" part for each track.
Example:

soundfile name: fancysound.ogg

"blckbeats.song1":{"sounds":[{**"name":" "**,"stream":"true"}],"category":"music"},

to 

"blckbeats.song1":{"sounds":[{**"name":"fancysound"**,"stream":"true"}],"category":"music"},

# blckbeats credit/info system
To give credit for each of the tracks you can simply go into the **lang folder** (assets/minecraft/lang/) of the soundpack and change the names to how you want them in the **en_us.json** .
Example:

**"Track1 - Title":" ",** ==> **"Track1 - Title":"Unstoppable",**

I recommend not adding links here since they aren't clickable/marked as such by the minecraft ingame Chat. Instead just refer to where the composer can be found.
Reading through the lang file you probably noticed the "Time" field for each track. This is where info for the tracktime goes to make the player able to set it. The time is calculated in minecraft game ticks, meaning you will have to calculate it from the tracktime:
(60*minutecount+secondcount)*20 = number of ticks the track lasts

Example:

soundfile lengh: (2:31)

minutecount=2

secondcount=31

60\*2= 120

120+31= 151

151\*20= **3020**

==> Time = 3020

