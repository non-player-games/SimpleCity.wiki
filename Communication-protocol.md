State data format:

```
{
    zoneGrid: number[][],
    money: number,
    peopleLocation: number[][],
    time: dateTime,
    RCINeed: number[3]
}
```

--- communication protocol

request
```
UUID methodName parameters...
```

response
```
request-UUID methodName data
```

--- MethodName
```
getZoneGrid: number[][],
getMoney: number,
getPeopleLocation: number[][],
getTime: number,
getRCINeed: number[3]

startGame
quitGame

setZoneGrid x y type

-- from systems to client
simulationTick state
```

--- ZoneGrid
```
enum ZoneType {
    NONE,
    RESIDENTIAL,
    COMMERCIAL,
    INDUSTRIAL
}
```

request example
```
-- 12:01
UUID-1 getGridData

-- 12:01
UUID-2 getMoney
```


response
```
-- 12:02
UUID-2 getMoney
{JSON data} of money

-- 12:03
UUID-1 getGridData
{JSON data} of grid
```

# General
The general form of input the simulation system receives is
``` 
uuid methodName varargs
```  
To be more precise, valid commands must match the regex:
```
^([0-9a-f-]{36})\s+([a-zA-Z]+)(\s+(.+))?$
```
The uuid is to assist the client in knowing what output corresponds to what input. Basically, if a command returns output, then whatever the uuid passed in with the input command will be the uuid of the output command.

## Methods 
We will show the various methods for interacting with the simulation system.
As a convention, we will show input from the client as `[IN] UUID methodName`.
The first part in brackets is not actually sent by the client. Rather, it is how
we differentiate for the reader input from output. For example, starting a game would be shown as:
```
[IN] 79da77d7-ab4b-47aa-97c3-966838279305 startGame
``` 
The client's input is: `79da77d7-ab4b-47aa-97c3-966838279305 startGame` 

### Start Game
```
[IN] 5f8643c6-7ee0-4b1d-97c8-37351a334f96 startGame
[OUT] 5f8643c6-7ee0-4b1d-97c8-37351a334f96  OK starting game
``` 

### Quit Game
```
7d5cc352-4150-4af9-980f-45d59788fb58 quitGame
7d5cc352-4150-4af9-980f-45d59788fb58 OK quitting game
```

### Get Game Time
```
ecd49d64-bb64-4330-90e3-2d0354d58538 getTime
ecd49d64-bb64-4330-90e3-2d0354d58538 4
```