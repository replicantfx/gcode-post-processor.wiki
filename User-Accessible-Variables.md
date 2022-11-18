
***
# Machine (m.)
## ```m.position```  Current position from machine origin (Home).  Treat as read only.

## ```m.units```  Machine default units (mm or inch)

```
    "units":"mm" or "inch"
```

## ```m.axis```  Defines the axis of the machine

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
    [
        [1,     0,      0,      0,      0],
        [0,     1,      0,      0,      0],
        [0,     0,      1,      0,      0],
        [0,     0,      0,      1,      0],
        [0,     0,      0,      0,      1]
    ]

EXAMPLE SCALE & TRANSLATE:
    [
        [Scale X, 0,       0,       0,       Translate X],
        [0,       Scale Y, 0,       0,       Translate Y],
        [0,       0,       Scale Z, 0,       Translate Z],
        [0,       0,       0,       Scale E, Translate E],
        [0,       0,       0,       0,       1          ]
    ]

```

***
# Stack (s.)

## ```s.command.raw ``` 

Command portion of original input line without any formatting

## ```s.command.formatted ``` 

Command portion of line, formatted as all caps and no white space

## ```s.comment ``` 

Comment portion (after ;) of input line without any formatting. 

## ```s.words ``` 

Command word/value pairs pulled from formatted command

## ```s.code ``` 

Contents between <<< CODE >>> markers.  Can be multi line.  To executed as JavaScript

## ```s.ref ``` 

Used by code blocks to communicate back to engine which command words were used.

```
EXAMPLE
        p.M = 104;
        p.S = startValue + (step * Math.floor((p.position.current.Z - zStart)/band));
        s.ref.push("M");
        s.ref.push("S");
```

***
# Modifying and Referencing User Variables

From user JavaScript code reference parameters via:

```JavaScript 
p.A
```

Setting

```JavaScript
p.B = 1*2+3;
```

Reading

```JavaScript
p.A = p.B + p.C;
let C = p.A * Math.sin(p.i);
```

NOTE: Anything that is assigned to in in-line code (p.# =) will automatically be pushed to the command stack and included in the output file. 

```JavaScript  
<<<p.M=104; p.s=235>>
  
Output File Result:
M104 T235
```

NOTE: If you reference a parameter in a custom function within userFunctions.js file, in that function you must push the command word to the ref stack.

```JavaScript  
<<<f.preHeat(235>;>>
  
exports.preHeat = function(temp){
  p.M = 104;
  p.S = temp;
  s.ref.push("M");
  s.ref.push("S");
}

Output File Result:
M104 T235
```

Users can also create custom parameter values on the fly. Once created, they will remain accessible until the post processing terminates. They do not remain persistent across distinct post processor executions.  New parameters are created by assigning p.NewVar = ___. They do not require a Let command.

```JavaScript
<<<
p.foo = 2 * 2;
p.myVar = 3;
p.X = p.myVar * p.foo;
console.log("X = "+p.X);
>>>

Results in "X = 12"
```
