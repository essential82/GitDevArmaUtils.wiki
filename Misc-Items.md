- ### Siren 

>Put on a trigger and place down an object with variable name loud Speaker. This siren is stock and sounds very close to European Civil Defense Sirens. 
Tested with 24 people, needs to be running locally
```
[] spawn {
    _distance = 100000;
    _loudSpeakers = [loudSpeaker];
    sleep 9;
    for [{_i = 0}, {_i < 5}, {_i = _i + 1}] do {   
        { _x say3D ["air_raid", _distance, 1]; } foreach _loudSpeakers; 
        sleep 9; 
    }
}
```

***


- ### Pre-assign team colors
> Choose color and paste in player init
```
this assignTeam "RED"
this assignTeam "GREEN"
this assignTeam "MAIN"
this assignTeam "BLUE"
this assignTeam "YELLOW"
```

***
