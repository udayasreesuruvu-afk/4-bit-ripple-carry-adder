# 4-Bit Ripple Carry Adder Using Verilog

## Project Description

This project implements a **4-bit Ripple Carry Adder (RCA)** using Verilog HDL.

A Ripple Carry Adder is a digital circuit used to add two binary numbers. It is constructed by connecting multiple full adders together. The carry output of each full adder is connected to the carry input of the next full adder.

The carry therefore "ripples" from the least significant bit to the most significant bit.

## Features

* 4-bit binary addition
* Uses four 1-bit full adders
* Supports carry input (`Cin`)
* Produces 4-bit sum (`Sum`)
* Produces carry output (`Cout`)
* Includes a Verilog testbench
* Includes multiple test cases
* Generates a VCD waveform file

## Project Structure

```text
4-bit-ripple-carry-adder/
├── ripple_carry_adder_4bit.v
├── ripple_carry_adder_4bit_tb.v
└── README.md
```

## Block Diagram

```text
       A0 ─────┐
       B0 ─────┤
       Cin ────┤
               ▼
          ┌─────────┐
          │ Full    │
          │ Adder 0 │
          └────┬────┘
               │ C1
               ▼
       A1 ──►┌─────────┐
       B1 ──►│ Full    │
       C1 ──►│ Adder 1 │
             └────┬────┘
                  │ C2
                  ▼
       A2 ──►┌─────────┐
       B2 ──►│ Full    │
       C2 ──►│ Adder 2 │
             └────┬────┘
                  │ C3
                  ▼
       A3 ──►┌─────────┐
       B3 ──►│ Full    │
       C3 ──►│ Adder 3 │
             └────┬────┘
                  │
                 Cout

       Sum[3:0] = outputs of the four full adders
```

## Inputs

| Signal |  Width | Description          |
| ------ | -----: | -------------------- |
| `A`    | 4 bits | First binary number  |
| `B`    | 4 bits | Second binary number |
| `Cin`  |  1 bit | Input carry          |

## Outputs

| Signal |  Width | Description              |
| ------ | -----: | ------------------------ |
| `Sum`  | 4 bits | Four-bit addition result |
| `Cout` |  1 bit | Final carry output       |

## Full Adder Logic

Each full adder uses the following equations:

```text
Sum = A XOR B XOR Cin

Cout = (A AND B) OR (B AND Cin) OR (A AND Cin)
```

## Example

For:

```text
A   = 0011
B   = 0101
Cin = 0
```

The calculation is:

```text
  0011
+ 0101
------
  1000
```

Therefore:

```text
Sum  = 1000
Cout = 0
```

## Expected Output

The testbench performs several additions.

```text
A      B      Cin    Sum      Cout

0011   0101    0     1000       0
0111   0100    0     1011       0
1111   0001    0     0000       1
1010   0101    0     1111       0
1000   1000    0     0000       1
1001   0110    1     0000       1
1111   1111    1     1111       1
```

## Expected Results

```text
3 + 5       = 8
7 + 4       = 11
15 + 1      = 16
10 + 5      = 15
8 + 8       = 16
9 + 6 + 1   = 16
15 + 15 + 1 = 31
```

## Simulation

### Using Icarus Verilog

Compile the design and testbench:

```bash
iverilog -o rca_sim ripple_carry_adder_4bit.v ripple_carry_adder_4bit_tb.v
```

Run the simulation:

```bash
vvp rca_sim
```

The testbench creates:

```text
ripple_carry_adder_4bit.vcd
```

## View Waveform

Using GTKWave:

```bash
gtkwave ripple_carry_adder_4bit.vcd
```

Add these signals:

```text
A
B
Cin
Sum
Cout
```

## Expected Waveform Values

```text
Time       A       B       Cin      Sum      Cout
-------------------------------------------------
0 ns      0011    0101      0      1000       0
10 ns     0111    0100      0      1011       0
20 ns     1111    0001      0      0000       1
30 ns     1010    0101      0      1111       0
40 ns     1000    1000      0      0000       1
50 ns     1001    0110      1      0000       1
60 ns     1111    1111      1      1111       1
```

## Advantages

* Simple design
* Easy to understand
* Easy to implement using full adders
* Can be extended to larger bit widths

## Disadvantage

The main disadvantage is **carry propagation delay**. Each full adder must wait for the carry from the previous stage before producing its final result.

## Conclusion

The 4-bit Ripple Carry Adder successfully adds two 4-bit binary numbers along with an optional carry input. The design uses four cascaded full adders, and the final carry propagates from the least significant bit to the most significant bit.

This project demonstrates the basic operation of binary addition and carry propagation in digital logic.
