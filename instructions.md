## Custom Instruction Set Architecture (ISA)

The CPU supports the following control, memory, ALU, and stack instructions.

**NOTE:** Each `X` bit in an opcode indicates whether the operand is read from a RAM address or passed as an immediate value (`0` = read from address, `1` = use immediate value directly).

| Instruction | Function | Opcode |
| --- | --- | --- |
| `JUMP <address>` | Sets the program counter to `<address>` so execution continues from that address | `0000_0001` |
| `SET address value` | Sets `value` at the given `address` | `0011_0001` |
| `LOAD ptr => var` | Reads the value from the address stored in `ptr` and writes it to `var` | `0011_0100` |
| `STORE var => ptr` | Stores the value at `var` into the address stored in `ptr` | `0011_0101` |
| `RAND address` | Stores a random number at the given `address` | `0011_0010` |
| `CALL <address>` | Saves the current program counter address on the stack and jumps to `<address>` | `0011_1000` |
| `RETURN` | Returns to the address at the top of the stack | `0011_1001` |
| `HALT` | Terminates program execution | `0001_1000` |
| `IF address <address>` | Checks the value at `address`; if non-zero, continues sequentially, otherwise jumps to `<address>` | `0000_0011` |
| `ADD address/value, address/value => address` | Adds two numbers and writes the result to the destination `address` | `10XX_0000` |
| `SUB address/value, address/value => address` | Subtracts two numbers and writes the result to the destination `address` | `10XX_0001` |
| `MUL address/value, address/value => address` | Multiplies two numbers and writes the result to the destination `address` | `10XX_0100` |
| `INCREMENT address` | Increments the value present at `address` in place | `110X_0010` |
| `INCREMENT address => address` | Increments the value present at the source `address` and stores it at the destination `address` | `111X_0010` |
| `DECREMENT address` | Decrements the value present at `address` in place | `110X_0011` |
| `DECREMENT address => address` | Decrements the value present at the source `address` and stores it at the destination `address` | `111X_0011` |
| `NEGATION address` | Flips the MSB of the value present at `address` in place | `110X_0110` |
| `NEGATION address => address` | Flips the MSB of the value present at the source `address` and stores it at the destination `address` | `111X_0110` |
| `COMPLEMENT address` | Flips all bits of the value present at `address` in place | `110X_0111` |
| `COMPLEMENT address => address` | Flips all bits of the value present at the source `address` and stores it at the destination `address` | `111X_0111` |
| `NOT address` | Sets the value to `0` if non-zero (and vice versa) at `address` in place | `110X_1111` |
| `NOT address => address` | Sets the value to `0` if non-zero (and vice versa) from the source `address` to the destination `address` | `111X_1111` |
| `SHIFT_RIGHT address/value, address/value => address` | Shifts bits right and stores the result at the destination `address` | `10XX_1000` |
| `SHIFT_LEFT address/value, address/value => address` | Shifts bits left and stores the result at the destination `address` | `10XX_1001` |
| `BW_AND address/value, address/value => address` | Performs `Bitwise AND` and stores the result at the destination `address` | `10XX_1010` |
| `BW_OR address/value, address/value => address` | Performs `Bitwise OR` and stores the result at the destination `address` | `10XX_1011` |
| `BW_NAND address/value, address/value => address` | Performs `Bitwise NAND` and stores the result at the destination `address` | `10XX_1100` |
| `BW_NOR address/value, address/value => address` | Performs `Bitwise NOR` and stores the result at the destination `address` | `10XX_1101` |
| `BW_XOR address/value, address/value => address` | Performs `Bitwise XOR` and stores the result at the destination `address` | `10XX_1110` |
