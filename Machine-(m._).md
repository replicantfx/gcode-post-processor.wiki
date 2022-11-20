## Default configuration

The machine configuration defaults to:

  * units: "mm",

  * axis:

```
    X: {
      home: 0,
    },
    Y: {
      home: 0,
    },
    Z: {
      home: 0,
    },
    E: {
      home: 0,
      extruder: null,
    }
```

  * distanceMode: "absolute",

  * eMode: "absolute",

  * sigFig: 4,

  * transform: 

```
    [1, 0, 0, 0, 0],
    [0, 1, 0, 0, 0],
    [0, 0, 1, 0, 0],
    [0, 0, 0, 1, 0],
    [0, 0, 0, 0, 1],
```

Users are encouraged to set their own defaults by including the following (Or modification thereof) at the beginning of inut file

```
<<<
  m.units = "mm";
  m.transform = [
    [1, 0, 0, 0, 10],
    [0, 1, 0, 0, 100],
    [0, 0, 1, 0, 1000],
    [0, 0, 0, 1, 0],
    [0, 0, 0, 0, 1],
  ];
  m.axis = {
    X: {
      home: 0,
    },
    Y: {
      home: 0,
    },
    Z: {
      home: 0,
    },
    E: {
      home: 0,
      extruder: null,
    },
  };
  m.distanceMode = "absolute";
  m.eMode = "absolute";
  m.sigFig = 4;
>>>
```

## ```m.position```  

Current position from machine origin (Home).  Treat as read only.

## ```m.units```  

Machine default units (mm or inch)

```
    "units":"mm" or "inch"
```

## ```m.axis```  

Defines the axis of the machine

```
    "axis":{

        "X":{
            "home" : 0
        },
        "Y":{
            "home" : 0
        },
        "Z":{
            "home" : 0
        },
        "E":{
            "home" : 0,
            "extruder" : null   // Identifies axis as extruder
        }
    }
```

## ```m.distanceMode```

```"
    distanceMode":"absolute" or "relative"
```


## ```m.eMode```

```
    "eMode":"absolute" or "relative"
```

## ```m.sigFig```

```
    "sigFig": 4 // Any real positive number, recommend 4-6
```

## ```m.transform```

Reference:  https://en.wikipedia.org/wiki/Transformation_matrix

This 4x4 matrix is applied to all coordinates in the output file.  Reference the above link for a description of how to use transform matrices.

```
DEFAULT:
    "transform":
    
        [1,     0,      0,      0,      0],
        [0,     1,      0,      0,      0],
        [0,     0,      1,      0,      0],
        [0,     0,      0,      1,      0],
        [0,     0,      0,      0,      1]
    

EXAMPLE SCALE & TRANSLATE:
    [
        [Scale X, 0,       0,       0,       Translate X],
        [0,       Scale Y, 0,       0,       Translate Y],
        [0,       0,       Scale Z, 0,       Translate Z],
        [0,       0,       0,       Scale E, Translate E],
        [0,       0,       0,       0,       1          ]
    ]

```