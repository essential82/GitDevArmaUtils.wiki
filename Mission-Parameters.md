### [Description.ext](https://community.bistudio.com/wiki/Description.ext)
> USAGE: _created in root of mission file_


```
Author = "Name Of Mission Author";
onLoadName = "Mission name displayed on mission load";
onLoadMission = "Descriptive text on mission load";
onLoadMissionTime = false;
overviewText = "Mission briefing";

class Header
{
    gameType = Coop;
    minPlayers = 1;
    maxPlayers = 32;
};
```

***
### Disable Chat, text or voice per channel
> via Description.ext
```
disableChannels[] = {
    {0, true, true}, //--- Global Chat
    {1, true, true}, //--- Side Chat
    {2, true, true}, //--- Command Chat
    {3, false, false}, //--- Group Chat
    {4, false, false}, //--- Vehicle Chat
    {5, false, false}, //--- Direct Chat
    {6, true, true} //--- System Chat﻿
};
```