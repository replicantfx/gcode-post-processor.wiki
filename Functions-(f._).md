The "f" object contains user definable functions that can be called by the post processor. User can create their own functions by assigning a new function to the "f" object:

``` 
    DEFINED:
    f.foo = function(){
        console.log("foo");
    }

    USED:
    f.foo();
```

This post processor ships with a few premade functions:

## ```f.scale = function (factor, relative = false)```

    Input:  factor      An array of scale factors, typically [X,Y,Z,E]
            relative    If true, factor is multiplied with previous value in transform
                        If false (default), factor overwites existing value in transform
    Output:
            None

    Effect: Modifies the machine transform to scale gcode the prescribed amount

## ``` f.translate = function (factor, relative = false) ```

    Input:  factor      An array of translation factors, typically [X,Y,Z,E]
            relative    If true, factor is added to previous value in transform
                        If false (default), factor overwites existing value in transform
    Output:
            None

    Effect: Modifies the machine transform to translate gcode the prescribed amount

## ``` f.tempAtHeight(zStart,startValue,step,band) ```

        [    ]              }-band    
        [    ]              }-band    
        [    ]     __zStart }-band    
     ___[####]___  __Bed           

    Input:  zStart:     Starting height in selected units (mm/inch)
            startValue: The temperature for the extruder to be set to for the first band
            step:       How much to step temperature with each new band
            band:       How many units (mm/inch) should be used for each tempStep

    Output:
            If above zStart     adds "M104 S[temp]" to output command
            else                adds nothing to output command

    Effect: None

## ``` f.feedrateMultiplyAtHeight(zStart,startValue,step,band) ```

        [    ]              }-band    
        [    ]              }-band    
        [    ]     __zStart }-band    
     ___[####]___  __Bed           

    Input:  zStart:     Starting height in selected units (mm/inch)
            startValue: The temperature for the extruder to be set to for the first band
            step:       How much to step temperature with each new band
            band:       How many units (mm/inch) should be used for each tempStep

    Output: None

    Effect: Feedrate multipier (FRM) is changed to the value indicated.
            Whenever gcode references the "F" rfxGlobal.parameter (feedrate), the
            original "F" value is stored in rfxGlobal.parameter but the value
            output to the new gcode file will be F = (FRM*F).
    
            Example:
            <<< f.feedrateMultiplyAtHeight(0,1.0,-0.1,10) >>> 
            Input line:     G1 X1 Z50 F100

            -Behind the scenes math:
                F =   F * FRM
                F = 100 * (1.0 + (-0.1 * Math.floor((50-0)/10))) 
                F = 100 * (1.0 - 0.5)
                F = 100 * 0.5
                F = 50

            output line     G1 X1 Z50 F50;

## ```f.extruderMultiplyAtHeight(zStart,startValue,step,band) ```

        [    ]              }-band    
        [    ]              }-band    
        [    ]     __zStart }-band    
     ___[####]___  __Bed           

    Input:  zStart:     Starting height in selected units (mm/inch)
            startValue: The temperature for the extruder to be set to for the first band
            step:       How much to step temperature with each new band
            band:       How many units (mm/inch) should be used for each tempStep

    Output: None

    Effect: Extruder multipier (EM) is changed to the value indicated.
            Whenever gcode references the "E" rfxGlobal.parameter (extruder value), the
            original "E" value is stored in rfxGlobal.parameter but the value
            output to the new gcode file will be E = (EM*E).
    
            Example:
            <<< f.extruderMultiplyAtHeight(0,1.0,-0.1,10) >>> 
            Input line:     G1 X1 Z50 E100

            -Behind the scenes math:
                E =   E * EM
                E = 100 * (1.0 + (-0.1 * Math.floor((50-0)/10))) 
                E = 100 * (1.0 - 0.5)
                E = 100 * 0.5
                E = 50

            output line     G1 X1 Z50 E50;  
