***
# Parameters (p.)

Parameters are those values that are persistently held in memory until changed by a GCode command. The default parameters are all Capital Letters, A, B, C...X, Y, Z. Post Processor does not assume the meaning of any command word except: 
- Axis letters are defined in machine.json.  
- "E" is predefined as the Extruder command word. 
- "F" is predefined as the Feedrate command word.
- "S" is predefined as the Spindle speed command word when proceeded by an M3 or M4 command word


## ``` p.A - p.Z ``` GCode Word Values
- All single letters, A-Z are associated with a Gcode word

**Example**

```
INPUT
    G1 X0 Y0 <<<p.X=2; p.Y=9;>>>
    G1 X1 Y1 <<<p.X=p.X*3; p.Y=p.X>>> ; Note, the X parameter in the line is loaded into memory prior to code execution.
    G1 Y2 <<<p.X=p.X*2>>> ; Since X is not set by this line, the previously loaded value of X is used and due to being 
                          ; referenced will automatically be added to the output line.

OUTPUT
    G1 X2 Y9
    G1 X3 Y3
    G1 Y6 X4
```

## ``` p.frm ``` Feedrate Multiplier

- Multiplication factor applied to feedrate values (F) upon writing to output file.
- Does not effect F value stored in parameters, nor read/write of F parameter.  
- Only applied at write time to output file.

**Example**

```
INPUT:
    G1 X1 F100 ; Line 1
    <<<p.frm = 0.5;>>>
    G1 X2 F100 ; Line 3

OUTPUT:
    G1 X1 F100 ; Line 1
    G1 X2 F50 ; Line 3
```

## ``` p.exm ``` Extruder Multiplier

- Multiplication factor applied to extruder distance (E) upon writing to output file.
- Does not affect E value stored in parameters, nor read/write of E parameter.  
- Only applied at write time to output file.

**Example**

```
INPUT:
    G1 X1 E100 ; Line 1
    <<<p.exm = 1.5>>>
    G1 X2 E150 ; Line 3

OUTPUT:
    G1 X1 F100 ; Line 1
    G1 X2 F50 ; Line 3
```

## ``` p.ssm ``` Spindle Speed Multiplier

- Multiplication factor applied to spindle speed values (S when associated with an M3 or M4 command) upon writing to output file.
- Does not effect S value stored in parameters, nor read/write of S parameter.  Does not affect any other S value.  
- Only applied at write time to output file.

**Example**

```
INPUT:
    <<<p.frm = 0.5;>>>
    M3 S1000 ; Line 1

OUTPUT:
    M3 S500 ; Line 1
```

## ``` p.temp.E ``` Extruder Temperature

**Example**

```
INPUT:
    M104 S100
    <<<p.temp.E*=2>>>
    M104 <<<p.S = p.temp.E>>>

OUTPUT:
    M104 S100 
    M104 S200 
```

## ``` p.temp.B ``` Bed Temperature

**Example**

```
INPUT:
    M140 S200
    <<<p.temp.B/=2>>>
    M140 <<<p.S = p.temp.B>>>

OUTPUT:
    M140 S200 
    M140 S100 
```
## ``` p.temp.C ``` Chamber Temperature

**Example**

```
INPUT:
    M141 S50
    M141 <<<p.S = p.temp.C+20>>>

OUTPUT:
    M141 S50 
    M141 S70 
```

## ``` p.position.current ``` Current Position Relative to Origin or set reference coordinates

```
INPUT:
    G1 X0 Y0 Z10 <<<if(p.position.current.Z > 5){p.Z = 5}>>>

OUTPUT:
    G1 X0 Y0 Z5
```

## ``` p.position.offset ``` Offset, when added to machine position, obtains current position
