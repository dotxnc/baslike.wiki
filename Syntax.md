## Syntax
From easiest to most complicated (ish) and using almost entirely code examples.

### Memory
An important thing to know about `BASLIKE` is the way "memory" works. There are (as of 0.8.1) currently 8 memory addresses available. There's also a snapshot buffer with the same size but there's a section for that. Each address stores a single 32bit integer which means no floating point numbers or massive numbers.

### Comments
Anything in between parenthesis gets ignored by the pre-pre-processor so the follow is valid syntax
```
MDS 0
ADD 5
(This is a comment
and it's multi-line)
ADD MDX
```

### Read and Write registers
The name is a bit misleading because the Write register is also the Read register in some cases depending on semantics. That being said the Write register is called `MDS` and the Read register is `MDX`. Both are set using a number or alternatively `MDS` can be set the value pointed to by `MDX`. I mention semantics earlier and that's because the IF statements technically read from the Write register for comparisons but for the sake of the syntax `MDS` is write and `MDX` is read. Example:
```
MDS 0 (Set write register to position 0 in memory)
MDX 1 (Set read register to position 1 in memory)
MDS MDX (Set write register to whatever value is at position {in this case} 1 in memory)
```

### IF statements
If statements are split into 3 different operations, `IFE`, `IFL`, and `IFG` meaning `Equal to`, `Less than`, and `Greater than`. There's also `ELS` for your typical else statement and `ENF` which ends the if statement and must be used after `ELS` or at the end of your if block. All of the if statements require either a number, argument, or `MDX`. Example:
```
MDS 1
SET 10
MDS 0
MDX 1
IFL 10
    PRN 0_LESS_THAN_TEN
ENF
```

### Math
There are 5 math operations, `SET`, `ADD`, `MUL`, `DIV`, and `NEG`. All of which (with the exception of `NEG`) require a number, argument, or `MDX`. I'm just going to assume you can guess what these do. `NEG` just negates `MDS`, no secondary op required.

### Labels and jumping
Labels are defined using `DEF` and then some string. Be careful as there is no guard against redefining labels and you `JMP` will just go to the first one it finds. The `JMP` operator jumps to a label specified by some string. Example:
```
IFE 0
    JMP X
ELS
    JMP Y
ENF
DEF X
PRN YUP_THATS_X
DEF Y
```

### Looping
There is no standard "FOR" or "WHILE" registers and as such you need to use a memory address as an iterator, an `IFL` call, and a label to do loops, it's actually fairly easy and isn't any faster than if I had implemented a "FOR" operation. Example:
```
DEF L
MDS 0
IFL 20
    (Do something)
    (Iterate and loop)
    MDS 0
    ADD 1
    JMP L
ENF
```

### Functions and arguments
So functions require a bit more explaining and I'll do that best I can then show a code example of a simple hashing algorithm using 2 integers. Functions are defined using the same method as labels but use `FNC` instead of `DEF` and come with the same lack of safety against redefinition. You can pass arguments to functions and can be checked using `ARG#` where `#` is some number between 0 and 9 meaning a max of 10 arguments. Arguments can be used in if blocks and Math operations and *only* inside a function. Calling a function is fairly simple, just use `CAL FUNC_NAME` but you can also provide arguments to the function by also adding `<args,here>` after the function name. There are 3 different kinds of arguments, Registers, Numbers, and Memory locations. Registers are passed by just using their name such as `MDS`. Numbers are obvious, you just put a number. Memory locations are passed as `#` and then some number between 0 and the memory max (currently as of 0.8.1 that max is `8`). Here is an example:
```
(Simple hashing algorithm)
(Written by libeako on SO)
(f{a,b} = s{a+b} + a)
(s{n} = n*{n+1}/2)

FNC S
    MDS 6
    MDX 6
    SET ARG0
    ADD 1
    MUL MDX
    DIV 2
END
FNC F
    MDS 7
    SET ARG0
    ADD ARG1
    CAL S <MDS>
    ADD ARG0
    PRN MDS
END
MDS 7
PRN HASHES:
CAL F <30,1337>
CAL F <18,463>
CAL F <54,183>
```

### Memory snapshots
In some cases it might be important to push and pop the memory stack for algorithms that require a lot of memory addresses. For this there is a snapshot buffer and 2 operations called `PUSH` and `POP`. `PUSH` copies the current memory buffer to the snapshot buffer and `POP` does the reverse.

### The `RET` register.
There is another standalone register apart from the 2 main ones that stores the return value of functions called `RET`. For the most part it acts exactly the same as `MDX` without requiring a memory address.