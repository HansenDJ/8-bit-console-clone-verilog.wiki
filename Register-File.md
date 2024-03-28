# Register Reference

| **Name** | **Conventional Usage** |                        **Notes**                        |
|:--------:|:----------------------:|:-------------------------------------------------------:|
|    r0    |   Routine Argument 1   |                       Caller Saved                      |
|    r1    |   Routine Argument 2   |                       Caller Saved                      |
|    r2    |   Routine Argument 3   |                       Caller Saved                      |
|    r3    |   Routine Argument 4   |                       Caller Saved                      |
|    r4    |     General Purpose    |                       Callee Saved                      |
|    r5    |     General Purpose    |                       Callee Saved                      |
|    r6    |     General Purpose    |                       Callee Saved                      |
|    r7    |     General Purpose    |                       Callee Saved                      |
|    r8    |     General Purpose    |                       Callee Saved                      |
|    r9    |     General Purpose    |                       Callee Saved                      |
|    ra    |     General Purpose    |                       Callee Saved                      |
|    rb    |      Device Select     | For future I/O controller implementation - Caller Saved |
|    rc    |   Memory Access Upper  |                       Caller Saved                      |
|    rd    |   Memory Access Lower  |                       Caller Saved                      |
|    rsh   |   Stack Pointer Upper  |            Tracked with push/pop instructions           |
|    rsl   |   Stack Pointer Lower  |            Tracked with push/pop instructions           |
|    rfl   |     Condition codes    |                 Cannot be directly used                 |

# General Purpose Registers
* 8-bit word size
* Any of them can be used together in any order for address operations
* Can be used for calculations without additional side effects
* 14 available

# Special Registers
TODO
