You can write MindMeld code using either the standard style (\*.mm files), or using the hexadecimal style (\*.hmm files). 

Standard style MindMeld commands have two characters each, formatted with the instruction character first, followed by the pointer character.

Hexadecimal style MindMeld commands are represented as single lowercase hex digits according to the following conversion table.  

|Standard Command|Hexadecimal Code|
|--- |--- |
|>A|0|
|>B|1|
|<A|2|
|<B|3|
|+A|4|
|+B|5|
|-A|6|
|-B|7|
|.A|8|
|.B|9|
|,A|a|
|,B|b|
|[A|c|
|[B|d|
|]A|e|
|]B|f|

Tips:  
 * Commands for pointer A are even, while commands for pointer B are odd.
 * Each type of instruction has two hex codes, one after the other. (> is 0 and 1, < is 2 and 3, etc)