# Spartan-6 DSP48A1 slice model

This Verilog project models the DSP48A1 arithmetic datapath with configurable pipeline stages, an 18 × 18 multiplier, a 48-bit post-adder/subtractor and output feedback. The saved Vivado build targets an **Artix-7 XC7A200T**. Spartan-6 identifies the slice being modeled.

[Top-level RTL](Verilog_Code/Spartan6_DSP48A1.v) · [Directed testbench](Verilog_Code/Spartan6_DSP48A1_tb.v) · [Project report](Ahmed_Nour_Project1.pdf) · [Synthesis files](Synthesis/)

## Datapath

~~~mermaid
flowchart LR
    A[A input] --> A1[A0 / A1] --> MUL[18 × 18 multiply]
    B[B input] --> B0[B0] --> PRE[Bypass or D ± B]
    D[D register] --> PRE
    PRE --> B1[B1] --> MUL
    B1 --> BC[BCOUT]
    MUL --> M[M register] --> X[X select]
    Cat[D low 12 bits / A1 / B1] --> X
    C[C register] --> Z[Z select]
    PC[PCIN] --> Z
    X --> ALU[48-bit add or subtract]
    Z --> ALU
    CY[Carry register] --> ALU
    ALU --> P[P register / PCOUT]
    P --> X
    P --> Z
~~~

The diagram follows the implemented direct B path. Both X and Z can select zero. The registered OPMODE controls the following choices.

| Bits | Function |
| --- | --- |
| [1:0] | X selects 0, zero-extended M, feedback P or the 48-bit concatenation of D[11:0], A1 and B1 |
| [3:2] | Z selects 0, PCIN, feedback P or registered C |
| 4 and 6 | Bit 4 enables the pre-adder. Bit 6 selects subtraction when high |
| 5 | Default carry source. CARRYINSEL can instead select the external CARRYIN |
| 7 | Low computes X + Z + carry. High computes Z − (X + carry) |

## Follow a result through the pipeline

In the first directed case, OPMODE is **0xDD**. With A = 20, B = 10, C = 350 and D = 25, the intended operation is **350 − 20 × (25 − 10) = 50**.

The default configuration bypasses A0 and B0. It enables A1, B1, C, D, OPMODE, M, P and both carry registers, with synchronous reset. The test holds the operands and mode stable with enables high.

| Rising edge after applying inputs | Value captured for this operation |
| --- | --- |
| 1 | D = 25, C = 350, A1 = 20 and OPMODE = 0xDD |
| 2 | B1 captures D − B = 15. BCOUT reflects B1 |
| 3 | M captures 20 × 15 = 300 |
| 4 | P captures C − M = 50. PCOUT mirrors P |

This trace applies to the first vector. When streaming different operands each cycle, align the direct B input and control signals with the registered D path. The paths have different register depths.

## Directed checks

The [testbench](Verilog_Code/Spartan6_DSP48A1_tb.v) exercises reset and four datapath selections. These are the expected comparisons in the source.

| OPMODE | Path | BCOUT | M | P check |
| --- | --- | ---: | ---: | --- |
| 0xDD | Pre-subtract, multiply, subtract from C | 15 | 300 | 50 |
| 0x10 | Pre-add and multiply, select zero on X and Z | 35 | 700 | 0 |
| 0x0A | Direct B and feedback on both inputs | 10 | 200 | Checks P against PCOUT only |
| 0xA7 | Subtract concatenated operands and carry from PCIN | 6 | 30 | 0xFE6FFFEC0BB1 with carry out 1 |

To run the bench from the repository root in the QuestaSim Tcl console, use a fresh work library.

~~~tcl
vlib work
vlog {*}[glob Verilog_Code/*.v]
vsim work.Spartan6_DSP48A1_tb
run -all
~~~

A mismatch prints the failing path and stops simulation. Inspect the transcript for errors before accepting the final completion message. The [report](Ahmed_Nour_Project1.pdf) contains the original simulation script, messages and waveforms on pages 16–18.

## Saved Vivado results

Page 22 of the report identifies Vivado 2018.2 and device xc7a200tffg1156-3. The [clock constraint](Synthesis/constraint/) specifies a 10 ns period. Page 27 shows the following implementation results.

| Metric | Reported value |
| --- | ---: |
| Worst setup slack | +3.119 ns |
| Worst hold slack | +0.059 ns |
| Failing setup / hold endpoints | 0 / 0 |
| Slice LUTs | 2,699 |
| Slice registers | 4,225 |
| DSP blocks | 1 |
| Block RAM tiles | 8 |

These totals include the integrated logic analyzer and debug hub. The analyzer alone accounts for 1,998 LUTs and all eight block RAM tiles. The timing figures describe the constrained paths in this build. They do not establish a maximum frequency for a Spartan-6 device.

## Known limits

- **B cascade.** The [selector](Verilog_Code/mux_b_bcin.v) produces BOUT, but B0 receives B directly. Changing B_INPUT to CASCADE currently leaves the multiplier on the direct B path.
- **Arithmetic.** The [multiplier](Verilog_Code/multiplier.v) uses unsigned operands and the X selector zero-extends M. Signed equivalence to a vendor primitive has not been established.
- **Feedback.** PCOUT is assigned directly from P. The 0x0A check therefore establishes output consistency without independently checking the feedback arithmetic.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for reuse and attribution.
