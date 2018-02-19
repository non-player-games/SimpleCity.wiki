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

setZoneGrid: x, y, type?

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