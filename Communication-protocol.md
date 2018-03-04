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
uuid methodName args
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
[IN] 7d5cc352-4150-4af9-980f-45d59788fb58 quitGame
[OUT] 7d5cc352-4150-4af9-980f-45d59788fb58 OK quitting game
```

### Get Game Time
```
[IN] ecd49d64-bb64-4330-90e3-2d0354d58538 getTime
[OUT] ecd49d64-bb64-4330-90e3-2d0354d58538 4
```

### Get Money
```
[IN] 782f25bb-5cb2-4081-95b7-f910579e4cbf getMoney
[OUT] 782f25bb-5cb2-4081-95b7-f910579e4cbf 100
```

### Get Zone Grid
```
[IN] b04c3cad-6a2b-46a0-b654-baf6228aecb3 getZoneGrid
[OUT] b04c3cad-6a2b-46a0-b654-baf6228aecb3 {"zones":[0,0,0,0],"size":{"x":2,"y":2}}
```

### Get People Location
[IN] 3347a452-6693-418f-a336-6c8edcd3163d getPeopleLocation
[OUT] 3347a452-6693-418f-a336-6c8edcd3163d {"zones":[0,0,0,0],"size":{"x":2,"y":2}}

### Get RCI Need
```
[IN] 96762725-16aa-4ad5-8931-dccf63cc618a getRCINeed
[OUT] 96762725-16aa-4ad5-8931-dccf63cc618a {"residential":0,"commercial":0,"industrial":0}
```

### Get Zone Grid
```
[IN] ba8acf5b-2ee0-47db-af66-973e7ed9bb9f setZoneGrid 0 0 1
```

### Quit Game
```
[IN] ba8acf5b-2ee0-47db-af66-973e7ed9bb9f quitGame          
[OUT] ba8acf5b-2ee0-47db-af66-973e7ed9bb9f OK quitting game
```

### Error
```
[IN] 
[OUT] ba8acf5b-2ee0-47db-af66-973e7ed9bb9f ERR error message
```

### Shutdown
```
[IN] ba8acf5b-2ee0-47db-af66-973e7ed9bb9f shutdown
[OUT] ba8acf5b-2ee0-47db-af66-973e7ed9bb9f OK shutting down simulation systems process
```