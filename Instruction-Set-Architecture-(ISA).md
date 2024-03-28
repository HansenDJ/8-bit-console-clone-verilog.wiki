Maximum Instruction Size: 3 Bytes (24 Bits)

Opcode | Destination Register | Source/Operand 1 | Immediate/Operand 2

The following is the current list of operations that will be supported:
| Opcode | Machine Code |                                 Description                                |      Usage     |   |
|--------|--------------|:--------------------------------------------------------------------------:|:--------------:|---|
| nop    | `0x00`       | No operation.                                                              | nop            |   |
| ld     |              | Load an integer from ROM into a register.                                  | ld r0, 11      |   |
| mov    |              | Move a value from one register to another.                                 | mov r0, r1     |   |
| xor    |              | Preform an XOR operation and store the result in the first argument.       | xor r0, r1, r2 |   |
| or     |              | Preform an OR operation and store the result in the first argument.        | or r0, r1, r2  |   |
| add    |              | Preform an ADD operation and store the result in the first argument.       | add r7, re, rf |   |
| lsr    |              | Preform an logical shift right and store the result in the first argument. | lsr r0, r1     |   |
| lsl    |              | Preform an logical shift left and store the result in the first argument.  | lsl r2, r2     |   |
| com    |              | Preform a bit-wise complement and store the result in the first argument.  | com r2, r6     |   |
| sub    |              | Preform an SUB operation and store the result in the first argument.       | sub r3, r2, r1 |   |
| inc    |              | Increment register value by one.                                           | inc r2         |   |
| dec    |              | Decrement register value by one.                                           | sub r1         |   |
| cp     |              | Compare values in two registers. Sets compare flag if they are equal.      | cp r0, r5      |   |
| jmp    |              | Jump to an address stored in a register.                                   | jmp rf         |   |
| jp     |              | Jump to an address stored in ROM. Supports labels.                         | jp Start       |   |
| jpc    |              | Jump to an address stored in ROM if compare flag is set.                   | jpc Branch     |   |
| jpnc   |              | Jump to an address stored in ROM if compare flag is not set.               | jpnc Loop      |   |