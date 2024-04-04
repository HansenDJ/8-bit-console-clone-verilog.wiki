# Typical Instruction

## Size

1-4 Bytes (8-32 Bits)

## Typical instruction layout

Condition | Opcode

Condition | Opcode | Destination Register

Condition | Opcode | Destination Register | 8-bit Immediate

Condition | Opcode | Destination Register | Source/Operand 1 | Immediate/Operand 2

Condition | Opcode | Destination Register Pair | 16-bit Immediate

Condition | Opcode | 16-bit Immediate

## Conditions


| Condition Name | Machine Code |         Notes         |
| :--------------: | :------------: | :----------------------: |
|      ` `      |     0000     |  No condition applied  |
|      `c`      |     0001     |    Handle carryout    |
|      `nc`      |     1001     |   Handle no carryout   |
|      `z`      |     0010     |     Check if equal     |
|      `nz`      |     1010     |   Check if not equal   |
|      `s`      |     0011     | Check negative signed |
|      `ns`      |     1011     | Check positive signed |
|      `p`      |     0100     |       Check odd       |
|      `np`      |     1100     |       Check even       |
|      `o`      |     0101     |    Handle overflow    |
|      `no`      |     1101     | Skip overflow handling |
|               |     0110     |         Unused         |
|               |     1110     |   Unused complement   |
|               |     0111     |         Unused         |
|               |     1111     |   Unused complement   |
|               |     1000     |     Unused special     |

# Instruction Set

## Min Instructions

These instructions only require a single byte. These can also all be conditional!

**Note the registers listed here are implicit. The accumulator is intended to be an often used register.**

The upper bit is reserved for indicating whether the instruction is regular or min instruction.


| Opcode  | Machine Code | Description                          |
| :-------- | -------------- | -------------------------------------- |
| nop     | `0x0`        | No operation                         |
| ret     | `0x1`        | Jump back to popped address on stack |
| inc r5  | `0x2`        | Increment accumulator                |
| dec r5  | `0x3`        | Decrement accumulator                |
| incw r4 | `0x4`        | Increment accumulator in wide mode   |
| decw r4 | `0x5`        | Decrement accumulator in wide mode   |
| push r5 | `0x6`        | Push accumulator to stack            |
| pop r5  | `0x7`        | Pop accumulator from stack           |

## Memory Instructions



| Opcode | Machine Code |                                Description                                |     Usage     |   |
| -------- | -------------- | :--------------------------------------------------------------------------: | :--------------: | --- |
| nop    | `0x00`       |                               No operation.                               |      nop      |   |
| ld     |              |                 Load an integer from ROM into a register.                 |   ld r0, 11   |   |
| mov    |              |                 Move a value from one register to another.                 |   mov r0, r1   |   |
| xor    |              |    Preform an XOR operation and store the result in the first argument.    | xor r0, r1, r2 |   |
| or     |              |    Preform an OR operation and store the result in the first argument.    | or r0, r1, r2 |   |
| add    |              |    Preform an ADD operation and store the result in the first argument.    | add r7, re, rf |   |
| lsr    |              | Preform an logical shift right and store the result in the first argument. |   lsr r0, r1   |   |
| lsl    |              | Preform an logical shift left and store the result in the first argument. |   lsl r2, r2   |   |
| com    |              | Preform a bit-wise complement and store the result in the first argument. |   com r2, r6   |   |
| sub    |              |    Preform an SUB operation and store the result in the first argument.    | sub r3, r2, r1 |   |
| inc    |              |                      Increment register value by one.                      |     inc r2     |   |
| dec    |              |                      Decrement register value by one.                      |     sub r1     |   |
| cp     |              |   Compare values in two registers. Sets compare flag if they are equal.   |   cp r0, r5   |   |
| jmp    |              |                  Jump to an address stored in a register.                  |     jmp rf     |   |
| jp     |              |             Jump to an address stored in ROM. Supports labels.             |    jp Start    |   |
| jpc    |              |          Jump to an address stored in ROM if compare flag is set.          |   jpc Branch   |   |
| jpnc   |              |        Jump to an address stored in ROM if compare flag is not set.        |   jpnc Loop   |   |
