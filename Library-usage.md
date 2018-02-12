## Library usage
Library usage is fairly simple.
___
```C
void execute(baslike_t* script, char* text);
```

Execute `script` with code `text`.
___
```C
void populate(baslike_t* script, char* text);
```

*INTERNAL* Populates the callstack of `script` using code `text`.
___
```C
int isop(char* opcode);
```
Returns the operation enum of `opcode`.
___
```C
void doop(baslike_t* script, int opcode);
```
*INTERNAL* Runs operation `opcode` in `script`.
___
```C
void reset(baslike_t* script);
```
Resets `script` values to defaults. This includes clearing stack, functions, memory, etc.
___
```C
void preprocess(baslike_t* script);
```
*INTERNAL* Preprocesses `script` to find functions and labels.
