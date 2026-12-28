# Custom Assembly Syntax

## Comments
```text
// Single-line comment
/* Multi-line comment */
```

## Number & Address Prefixes
- **Binary literal:** prefix with `0b`
- **Direct / manual RAM address:** prefix with `&`

```text
SET &100 0b00001010
```

> **Note:** Although RAM is byte-addressable (8-bit data bus), the ALU operates on **16-bit values** by reading and writing **two consecutive RAM addresses**.

## Control Flow & Memory
Place a `<label>` at the end of any instruction line to mark it as a jump or call target.
- Multiple space-separated labels can sit on the same line.
- Variables auto-allocate 2-byte RAM slots on first use with no declaration keyword.

```text
JUMP <label>
SET ABC 5
RAND ABC         <label>
IF ABC <else>
...
...              <else>
...
HALT
```

## Binary ALU Operations (4 Operand-Mode Combinations)
```text
ADD ABC, DEF => GHI
ADD ABC, 456 => GHI
ADD 456, ABC => GHI
ADD 123, 456 => GHI
```
> **Note:** The same four forms apply to all other binary ALU operations (`SUB`, `MUL`, `SHIFT_RIGHT`, `SHIFT_LEFT`, `BW_AND`, `BW_OR`, `BW_NAND`, `BW_NOR`, `BW_XOR`).

## Unary ALU Operations
```text
INCREMENT ABC
INCREMENT ABC => DEF
```
> **Note:** The same two forms apply to `DECREMENT`, `NEGATION`, `COMPLEMENT`, and `NOT`.

## Pointer Operations
```text
LOAD ptr => var
STORE var => ptr
```

## Function Calls
```text
CALL <func>
...
ADD A, B => C    <func>
RETURN
```

## Assembler Directive (Optional)
Place `__START_CODE_FROM <address_index>` on the last line to specify the starting RAM address where assembled instructions should be loaded.

## Snake Game
```text
// RAM & MMIO Layout (16-bit values = 2 bytes each)
// Snake body array: 1000+ (head at 1000, 2 bytes per segment)
// Input MMIO:       2000-2999 (W=2000, S=2002, A=2004, D=2006)
// Output MMIO:      3000-3599 (10x10 RGB framebuffer, 6 bytes/pixel: R, G, B)
// Screen trigger:   4900 (write 1 then 0 to refresh display)
// Program start:    5000 (__START_CODE_FROM 5000)

SET colorBlack 0
SET colorLightGreen 150
SET colorDarkGREEN 255
SET colorRed 200

SET outputDeviceAddr 4900
SET outputDeviceEnable 1
SET outputDeviceDisable 0

CALL <restart>


SET keyAddr 2000                                                        <updateFrame>
LOAD keyAddr => keyW
SET keyAddr 2002
LOAD keyAddr => keyS
SET keyAddr 2004
LOAD keyAddr => keyA
SET keyAddr 2006
LOAD keyAddr => keyD

IF keyW <xp1>
    SET dir 1
    JUMP <xp11>
IF keyS <xp2>   <xp1>
    SET dir 2
    JUMP <xp12>
IF keyA <xp3>   <xp2>
    SET dir 3
    JUMP <xp13>
IF keyD <xp4>   <xp3>
    SET dir 4
    JUMP <xp14>

SET bodyPointer 998         <xp11> <xp12> <xp13> <xp14>     <xp4>
ADD bodyPointer, snakeLen => bodyPointer
ADD bodyPointer, snakeLen => bodyPointer
    SUB 1000, bodyPointer => temp                       <snakeMoveLoop1>
    IF temp <bodyMoved>
        SUB bodyPointer, 2 => bodyPointerPrevious
        LOAD bodyPointerPrevious => temp
        STORE temp => bodyPointer
        ADD bodyPointerPrevious, 0 => bodyPointer
        JUMP <snakeMoveLoop1>
LOAD bodyPointer => temp                                        <bodyMoved>



SUB dir, 1 => temp3
NOT temp3
IF temp3 <x1>
    SUB temp, 10 => temp
    BW_AND temp, 0b1000000000000000 => temp2
    IF temp2 <xq1>
        ADD temp, 100 => temp
        JUMP <xe1>
SUB dir, 2 => temp3    <x1>
NOT temp3
IF temp3 <x2>
    ADD temp, 10 => temp
    SUB temp, 100 => temp2
    BW_AND temp2, 0b1000000000000000 => temp2
    NOT temp2
    IF temp2 <xq2>
        SUB temp, 100 => temp
        JUMP <xe2>
SUB dir, 3 => temp3    <x2>
NOT temp3
IF temp3 <x3>
    SUB temp, 1 => temp
    BW_AND temp, 0b1000000000000000 => temp2
    IF temp2 <xq3>
        ADD temp, 10 => temp
        JUMP <xe3>
    ADD temp, 0 => temp4        <xq3>
    SUB temp4, 10 => temp4      <collisionLoop1>
    BW_AND temp4, 0b1000000000000000 => temp5
    IF temp5 <xe11>
        ADD temp4, 10 => temp4
        SUB temp4, 9 => temp4
        IF temp4 <xe21>
            JUMP <xe3>
        ADD temp, 10 => temp    <xe21>
        JUMP <xe3>
    JUMP <collisionLoop1>    <xe11>
SUB dir, 4 => temp3    <x3>
NOT temp3
IF temp3 <x4>
    ADD temp, 1 => temp
    SUB temp, 100 => temp2
    BW_AND temp2, 0b1000000000000000 => temp2
    NOT temp2
    IF temp2 <xq4>
        SUB temp, 10 => temp
        JUMP <xe4>
    ADD temp, 0 => temp4        <xq4>
    SUB temp4, 10 => temp4      <collisionLoop2>
    BW_AND temp4, 0b1000000000000000 => temp5
    IF temp5 <xe12>
        ADD temp4, 10 => temp4
        SUB 0, temp4 => temp4
        IF temp4 <xe22>
            JUMP <xe3>
        SUB temp, 10 => temp    <xe22>
        JUMP <xe3>
    JUMP <collisionLoop2>    <xe12>
STORE temp => bodyPointer     <x4>      <xq1> <xq2>                <xe1> <xe2> <xe3> <xe4>


SET tempPtr 1000
LOAD tempPtr => input
SET bodyPointer 1002
SET i 1
LOAD bodyPointer => temp        <checkingLoop1c>
SUB input, temp => temp
NOT temp
IF temp <xq11c>
    CALL <restart>
    JUMP <updateFrame>
ADD bodyPointer, 2 => bodyPointer    <xq11c>
ADD i, 1 => i
SUB snakeLen, i => temp
IF temp <xq12c>
    JUMP <checkingLoop1c>

CALL <drawMap>      <xq12c>


ADD food, 0 => input
CALL <checkBodyPresent>
SUB returnVal, 2 => temp
NOT temp
IF temp <xq27>
    ADD snakeLen, 1 => snakeLen
    SUB snakeLen, 100 => gameWin
    NOT gameWin
    IF gameWin <xqt11>
        CALL <restart>
        JUMP <updateFrame>
    CALL <spawnFood>        <xqt11>


STORE outputDeviceEnable => outputDeviceAddr        <xq27>
STORE outputDeviceDisable => outputDeviceAddr
JUMP <updateFrame>

SET snakeLen 5    <restart>
SET food 0

SET tempPtr 1000
SET pos 45
STORE pos => tempPtr
ADD pos, 9 => pos
SET i 4
ADD tempPtr, 2 => tempPtr   <xq02>
ADD pos, 1 => pos
STORE pos => tempPtr
SUB i, 1 => i
IF i <xq01>
    JUMP <xq02>
SET dir 1   <xq01>
CALL <spawnFood>
RETURN


RAND random     <spawnFood>
SHIFT_RIGHT random, 9 => random
SUB 99, snakeLen => spawnArea
SUB spawnArea, random => temp       <spawnLoop>
BW_AND temp, 0b1000000000000000 => temp
IF temp <xq41>
    SHIFT_RIGHT random, 1 => random
    JUMP <spawnLoop>
SET j 0 <xq41>
ADD j, 0 => input       <searchingLoop>
CALL <checkBodyPresent>
IF returnVal <spawnIncr>
    ADD random, 1 => random
ADD j, 1 => j <spawnIncr>
ADD random, 1 => temp
SUB j, temp => temp
BW_AND temp, 0b1000000000000000 => temp
IF temp <xq42>
    JUMP <searchingLoop>
ADD random, 0 => food    <xq42>
RETURN


SET returnVal 0                                                                                 <checkBodyPresent>
SET bodyPointer 1000
SET i 0
LOAD bodyPointer => temp        <checkingLoop1>
SUB input, temp => temp
NOT temp
IF temp <xq11>
    SET returnVal 1
    SET temp 1000
    SUB bodyPointer, temp => temp
    NOT temp
    IF temp <xq13>
        SET returnVal 2
    RETURN      <xq13>
ADD bodyPointer, 2 => bodyPointer    <xq11>
ADD i, 1 => i
SUB snakeLen, i => temp
IF temp <xq12>
    JUMP <checkingLoop1>
RETURN          <xq12>


SET k 0                                                                                  <drawMap>
SET pixelI 3000
ADD k, 0 => input                                 <paintingLoop>
CALL <checkBodyPresent>


SUB food, k => temp2
IF temp2 <xq28>
    STORE colorBlack => pixelI
    JUMP <xq29>
STORE colorRed => pixelI        <xq28>
ADD pixelI, 2 => pixelI         <xq29>

IF returnVal <xq21>
    SET temp 2
    SUB temp, returnVal => temp
    IF temp <xq22>
        STORE colorDarkGREEN => pixelI
        JUMP <xq23>
    STORE colorLightGreen => pixelI     <xq22>
    JUMP <xq24>

STORE colorBlack => pixelI      <xq21>
ADD pixelI, 2 => pixelI             <xq23> <xq24>
STORE colorBlack => pixelI
ADD pixelI, 2 => pixelI

ADD k, 1 => k           
SUB k, 100 => temp
IF temp <xq26>
    JUMP <paintingLoop>


RETURN          <xq26>

__START_CODE_FROM 5000
```