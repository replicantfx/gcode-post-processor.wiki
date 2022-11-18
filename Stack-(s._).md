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
