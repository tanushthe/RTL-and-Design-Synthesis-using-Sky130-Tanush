# RTL Design and Synthesis using SKY130 – 5-Day Workshop

This repository documents my work in the **VSD RTL Design and Synthesis Workshop using Verilog and the SkyWater SKY130 PDK**. It covers RTL simulation with **Icarus Verilog** and **GTKWave**, logic synthesis with **Yosys**, technology mapping to the `sky130_fd_sc_hd` standard-cell library, and gate-level simulation (GLS).

---

## Table of Contents

- [Tools and Environment](#tools-and-environment)
- [Day 1 – Introduction to Verilog RTL Design and Synthesis](#day-1--introduction-to-verilog-rtl-design-and-synthesis)
- [Day 2 – Timing Libs, Hierarchical vs Flat Synthesis, Flop Coding Styles](#day-2--timing-libs-hierarchical-vs-flat-synthesis-flop-coding-styles)
- [Day 3 – Combinational and Sequential Optimisations](#day-3--combinational-and-sequential-optimisations)
- [Day 4 – GLS, Blocking vs Non-Blocking, Synthesis-Simulation Mismatch](#day-4--gls-blocking-vs-non-blocking-synthesis-simulation-mismatch)
- [Day 5 – If/Case Constructs, For Loop and For-Generate](#day-5--ifcase-constructs-for-loop-and-for-generate)
- [Observations: Differences from the Workshop Videos](#observations-differences-from-the-workshop-videos)
- [Challenges Faced and How I Solved Them](#challenges-faced-and-how-i-solved-them)
- [Key Takeaways](#key-takeaways)
- [Acknowledgements](#acknowledgements)

---

## Tools and Environment

| Tool | Purpose |
|---|---|
| **Icarus Verilog (iverilog)** | Compiles and simulates Verilog designs and testbenches |
| **GTKWave** | Views the `.vcd` waveform dumps produced by simulation |
| **Yosys** (0.47 in the VSD VM, 0.33 in WSL) | Logic synthesis and technology mapping |
| **ABC** (inside Yosys) | Maps generic logic to standard cells from the `.lib` |
| **SKY130 `sky130_fd_sc_hd__tt_025C_1v80.lib`** | Standard-cell library: typical process, 25 °C, 1.8 V |

Labs were run first in the VSD Ubuntu VM (VirtualBox) and later in **Ubuntu 24.04 on WSL** after the VM's host disk failed (see [Challenges](#challenges-faced-and-how-i-solved-them)).

### Setup

```bash
mkdir -p ~/VLSI && cd ~/VLSI
git clone https://github.com/kunalg123/sky130RTLDesignAndSynthesisWorkshop.git
cd sky130RTLDesignAndSynthesisWorkshop/verilog_files
```

### Standard synthesis flow

```tcl
read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog <design>.v
synth -top <top_module>
flatten                       # only needed for hierarchical designs
opt_clean -purge              # removes unused cells/wires (Day 3)
dfflibmap -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib   # maps flip-flops
abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib         # maps logic
show
write_verilog -noattr <design>_netlist.v
```

### Helper shortcuts

To run the many labs quickly, I wrapped the flows in three shell functions (see [`scripts/shortcuts.sh`](scripts/shortcuts.sh)):

| Command | Does |
|---|---|
| `sim <design>` | `iverilog <design>.v tb_<design>.v`, runs it, opens GTKWave |
| `syn <design>` | Full Yosys flow above, writes `<design>_netlist.v`, shows the schematic |
| `gls <design>` | Simulates the synthesised netlist with the SKY130 cell models and the original testbench |

---

## Day 1 – Introduction to Verilog RTL Design and Synthesis

### Concepts

- **Simulator:** checks a design by applying stimulus from a **testbench** and observing outputs. iverilog is event-driven: it re-evaluates outputs only when an input changes, and dumps changes to a `.vcd` file.
- **Synthesis:** converts RTL into a **gate-level netlist** using cells from a `.lib` file. The `.lib` contains several "flavours" of each cell (e.g. `and2_0`, `and2_1`, `and2_4`), trading off speed against area and power.
- The **same testbench** can be reused to verify the netlist (gate-level simulation).

### Lab: `good_mux` – 2:1 multiplexer

```verilog
module good_mux (input i0, input i1, input sel, output reg y);
  always @(*) begin
    if (sel) y <= i1;
    else     y <= i0;
  end
endmodule
```

**Synthesis:** Yosys mapped the whole design to a single `sky130_fd_sc_hd__mux2_1` cell.

![good_mux synthesis](images/day1_good_mux_synth.png)

---

## Day 2 – Timing Libs, Hierarchical vs Flat Synthesis, Flop Coding Styles

### Understanding the `.lib` file

`sky130_fd_sc_hd__tt_025C_1v80` encodes the **PVT corner**:

- `tt`: typical-typical process
- `025C`: 25 °C temperature
- `1v80`: 1.8 V supply

Each cell entry describes its function, area, leakage power, pin capacitances and timing tables. Wider cells (e.g. `and2_4` vs `and2_0`) are faster but use more area and power.

### Lab: Hierarchical vs flat synthesis – `multiple_modules`

```verilog
module sub_module1 (input a, input b, output y); assign y = a & b; endmodule
module sub_module2 (input a, input b, output y); assign y = a | b; endmodule

module multiple_modules (input a, input b, input c, output y);
  wire net1;
  sub_module1 u1 (.a(a), .b(b), .y(net1));
  sub_module2 u2 (.a(net1), .b(c), .y(y));
endmodule
```

| Hierarchical (`show multiple_modules`) | Flattened (after `flatten`) |
|---|---|
| ![hier](images/day2_multiple_modules_hier.png) | ![flat](images/day2_multiple_modules_flat.png) |

- **Hierarchical:** the netlist keeps `sub_module1` and `sub_module2` as separate instances (`u1`, `u2`).
- **Flat:** the hierarchy is dissolved and the top module directly contains the `and2` and `or2` cells.

### Lab: Flip-flop coding styles

#### Asynchronous reset – `dff_asyncres`

```verilog
always @(posedge clk, posedge async_reset)
  if (async_reset) q <= 1'b0;
  else             q <= d;
```

| Waveform | Synthesis |
|---|---|
| ![](images/day2_dff_asyncres_waveform.png) | ![](images/day2_dff_asyncres_synth.png) |

`q` drops to 0 **immediately** when `async_reset` rises, without waiting for a clock edge. It maps to `dfrtp` (a D flop with an active-low reset); the inverter converts the active-high reset to `RESET_B`.

#### Asynchronous set – `dff_async_set`

| Waveform | Synthesis |
|---|---|
| ![](images/day2_dff_async_set_waveform.png) | ![](images/day2_dff_async_set_synth.png) |

`q` goes to 1 immediately when `async_set` is high. It maps to `dfstp` (a flop with an active-low set) plus an inverter.

#### Synchronous reset – `dff_syncres`

```verilog
always @(posedge clk)
  if (sync_reset) q <= 1'b0;
  else            q <= d;
```

| Waveform | Synthesis |
|---|---|
| ![](images/day2_dff_syncres_waveform.png) | ![](images/day2_dff_syncres_synth.png) |

The reset takes effect only at the **next clock edge**. No special reset flop is needed: the reset becomes ordinary logic in front of `D` (`nor2b` computes `d & !sync_reset`) feeding a plain `dfxtp` flop. The unused `async_reset` port is left unconnected.

### Lab: Optimisations with special multipliers

| `mul2`: `y = a * 2` | `mult8`: `y = a * 9` |
|---|---|
| ![](images/day2_mult2_synth.png) | ![](images/day2_mult8_synth.png) |

- **`a * 2`:** a left shift, so `y = {a, 1'b0}`. **No gates** are needed, only rewiring.
- **`a * 9`** (3-bit `a`): `a*8 + a = {a, a}`. Again **zero cells**; Yosys reports "nothing to map".

---

## Day 3 – Combinational and Sequential Optimisations

### Concepts

- **Constant propagation:** inputs tied to 0/1 simplify the logic around them.
- **Boolean logic optimisation:** expressions are reduced to the simplest form (e.g. K-maps, Quine–McCluskey).
- **Sequential constant propagation:** a flop whose output is **always** the same constant can be replaced by that constant.
- **Unused-output optimisation:** logic and flops that don't affect any output are removed.

`opt_clean -purge` was added to the flow to remove unused cells and wires.

### Combinational optimisation

| Design | RTL | Optimised result |
|---|---|---|
| `opt_check` | `y = a ? b : 0` | Single **AND2** (`y = a & b`) |
| `opt_check2` | `y = a ? 1 : b` | Single **OR2** (`y = a \| b`) |
| `opt_check3` | `y = a ? (c ? b : 0) : 0` | Single **AND3** (`y = a & b & c`) |
| `opt_check4` | `y = a ? (b ? (a & c) : c) : !c` | Single **XNOR2** (`y = a ~^ c`); `b` drops out completely |

| opt_check | opt_check2 |
|---|---|
| ![](images/day3_opt_check_synth.png) | ![](images/day3_opt_check2_synth.png) |

| opt_check3 | opt_check4 |
|---|---|
| ![](images/day3_opt_check3_synth.png) | ![](images/day3_opt_check4_synth.png) |

#### Multiple-module optimisation

| `multiple_module_opt` | `multiple_module_opt2` |
|---|---|
| ![](images/day3_multiple_module_opt_synth.png) | ![](images/day3_multiple_module_opt2_synth.png) |

- **`multiple_module_opt`:** after `flatten`, the submodules with constant inputs collapse. The whole design becomes `y = c | (a & b)`, a single **`a21o`** cell. Input `d` is unused.
- **`multiple_module_opt2`:** a constant 0 propagates through the AND chain, so the output is **tied to `1'b0`** and no cells remain.

### Sequential optimisation

| Design | Behaviour | Flop kept? | Waveform | Synthesis |
|---|---|---|---|---|
| `dff_const1` | Reset → 0, otherwise 1 | ✅ Yes (`dfrtp`). q is 0 until the first clock edge after reset is released, so it isn't constant. | ![](images/day3_dff_const1_waveform.png) | ![](images/day3_dff_const1_synth.png) |
| `dff_const2` | Reset → 1, otherwise 1 | ❌ No. q is always 1, so it's replaced by `1'1`. | ![](images/day3_dff_const2_waveform.png) | ![](images/day3_dff_const2_synth.png) |
| `dff_const3` | q1: reset → 0, else 1; q: reset → 1, else q1 | ✅ Both (`dfrtp` + `dfstp`). q briefly dips to 0 for one cycle after reset. | ![](images/day3_dff_const3_waveform.png) | ![](images/day3_dff_const3_synth.png) |
| `dff_const4` | q1, q: reset → 1, else 1 | ❌ No. Both outputs are always 1. | ![](images/day3_dff_const4_waveform.png) | ![](images/day3_dff_const4_synth.png) |
| `dff_const5` | q1, q: reset → 0, else q1 ← 1, q ← q1 | ✅ Both (`dfrtp` × 2) | ![](images/day3_dff_const5_waveform.png) | ![](images/day3_dff_const5_synth.png) |

**Rule:** a flop is removed only if its output is constant **at every point in time**. Even a one-cycle difference (as in `dff_const1` and `dff_const3`) means the flop must stay.

### Unused-output optimisation – `counter_opt`

```verilog
reg [2:0] count;
assign q = count[0];
always @(posedge clk, posedge reset)
  if (reset) count <= 3'b000;
  else       count <= count + 1;
```

| Waveform | Synthesis |
|---|---|
| ![](images/day3_counter_opt_waveform.png) | ![](images/day3_counter_opt_synth.png) |

Although a 3-bit counter is described, only `count[0]` drives the output. Yosys keeps **only one flop**, which simply toggles (`clkinv` feedback into `D`). The `count[2:1]` flops and the adder are removed.

> **Note:** `counter_opt2.v` (where the output depends on all three bits, so all three flops are kept) declares its module as `counter_opt`, so `synth -top counter_opt2` fails with "Module not found". It would need `syn counter_opt2 counter_opt`. I didn't capture this variant.

---

## Day 4 – GLS, Blocking vs Non-Blocking, Synthesis-Simulation Mismatch

### Concepts

- **Gate-Level Simulation (GLS):** the synthesised netlist is simulated with the **same testbench** as the RTL. This confirms the netlist is logically correct, and with delay-annotated models it can also check timing.
- **Synthesis-simulation mismatch** happens when the RTL simulation and the synthesised hardware behave differently. Common causes:
  1. **Missing signals in the sensitivity list:** the simulator only re-evaluates on listed signals, but synthesis builds combinational logic regardless.
  2. **Blocking (`=`) vs non-blocking (`<=`) assignments:** blocking statements execute in order, so statement order changes simulation behaviour.
  3. **Non-standard Verilog coding.**
- **Rule of thumb:** use `<=` in sequential (`posedge clk`) blocks and `=` in combinational blocks, ordering blocking statements so each value is computed before it is used.

### GLS command

```bash
iverilog -DFUNCTIONAL -DUNIT_DELAY=#1 \
  ../my_lib/verilog_model/primitives.v \
  ../my_lib/verilog_model/sky130_fd_sc_hd.v \
  <design>_netlist.v tb_<design>.v
./a.out && gtkwave tb_<design>.vcd
```

### Lab 1: `ternary_operator_mux` (no mismatch)

```verilog
assign y = sel ? i1 : i0;
```

| RTL simulation | Synthesis | GLS |
|---|---|---|
| ![](images/day4_ternary_operator_mux_rtl_waveform.png) | ![](images/day4_ternary_operator_mux_synth.png) | ![](images/day4_ternary_operator_mux_gls_waveform.png) |

RTL and GLS waveforms **match**. The design maps to a single `mux2_1`.

### Lab 2: `bad_mux` (mismatch from an incomplete sensitivity list)

```verilog
always @(sel)          // i0 and i1 are missing!
  if (sel) y <= i1;
  else     y <= i0;
```

| RTL simulation | Synthesis | GLS |
|---|---|---|
| ![](images/day4_bad_mux_rtl_waveform.png) | ![](images/day4_bad_mux_synth.png) | ![](images/day4_bad_mux_gls_waveform.png) |

- **RTL:** `y` only updates when `sel` changes and ignores activity on `i0`/`i1`, so it looks like a latch or flop.
- **Synthesis:** ignores the sensitivity list and builds a normal `mux2_1`.
- **GLS:** `y` correctly follows the selected input. **This is a synthesis-simulation mismatch.** The fix is `always @(*)`.

### Lab 3: `blocking_caveat` (mismatch from blocking-assignment order)

```verilog
always @(*) begin
  d = x & c;     // uses x BEFORE it is updated
  x = a | b;
end
```

| RTL simulation | Synthesis | GLS |
|---|---|---|
| ![](images/day4_blocking_caveat_rtl_waveform.png) | ![](images/day4_blocking_caveat_synth.png) | ![](images/day4_blocking_caveat_gls_waveform.png) |

- **RTL:** `d` is computed with the **previous** value of `x`, so simulation behaves as if a flop sits on `x`.
- **Synthesis:** produces `d = (a | b) & c`, a single `o21a` cell, with no flop.
- **GLS:** `d` matches the intended combinational function. **Mismatch.** The fix is to swap the two statements.

---

## Day 5 – If/Case Constructs, For Loop and For-Generate

### Concepts

- `if` and `case` must be used inside `always` blocks.
- **Incomplete `if`** (no final `else`) or **incomplete `case`** (no `default`) means the output must hold its old value on uncovered paths, so an **inferred latch** appears. This is almost always unintended in combinational logic.
- **Partial assignments:** if any output isn't assigned in every branch, that output gets a latch, even when `default` is present.
- **Overlapping `case` items** (e.g. `2'b10` and `2'b1?`) can cause a synthesis-simulation mismatch.
- **`for` loop** (inside `always`): used to *evaluate* expressions, e.g. a wide mux.
- **`for generate`** (outside `always`): used to *instantiate* hardware many times, e.g. a ripple-carry adder.

### Incomplete `if` → latch

#### `incomp_if`

```verilog
always @(*)
  if (i0) y <= i1;   // no else
```

| Waveform | Synthesis |
|---|---|
| ![](images/day5_incomp_if_waveform.png) | ![](images/day5_incomp_if_synth.png) |

When `i0` is 0, `y` **holds** its last value. Synthesis infers a **D-latch** (`$_DLATCH_P_`) with `D = i1` and `E = i0`.

#### `incomp_if2`

```verilog
always @(*)
  if (i0)      y <= i1;
  else if (i2) y <= i3;   // no final else
```

| Waveform | Synthesis |
|---|---|
| ![](images/day5_incomp_if2_waveform.png) | ![](images/day5_incomp_if2_synth.png) |

A `mux2` selects `i1`/`i3`, and a `nor2` of `i0`, `i2` drives the enable of a latch (`$_DLATCH_N_`). The latch holds when both `i0` and `i2` are 0.

### Case statements

#### `incomp_case` (no default) vs `comp_case` (with default)

| `incomp_case` waveform | `comp_case` waveform |
|---|---|
| ![](images/day5_incomp_case_waveform.png) | ![](images/day5_comp_case_waveform.png) |

- **`incomp_case`:** for `sel = 2'b1x`, no branch assigns `y`, so it **latches** (see the flat region in the waveform).
- **`comp_case`:** `default: y = i2;` covers every value, so the design is purely combinational and **no latch** is inferred.

#### `partial_case_assign`

```verilog
case (sel)
  2'b00: begin y = i0; x = i2; end
  2'b01: y = i1;                     // x NOT assigned here
  default: begin x = i1; y = i2; end
endcase
```

![](images/day5_partial_case_assign_synth.png)

Even with `default`, `x` isn't assigned for `sel = 2'b01`, so a **latch is inferred on `x` only** (`$_DLATCH_P_`), while `y` stays combinational (`a221o`).

#### `bad_case` (overlapping case items)

```verilog
case (sel)
  2'b00: y = i0;
  2'b01: y = i1;
  2'b10: y = i2;
  2'b1?: y = i3;   // overlaps with 2'b10
endcase
```

| RTL simulation | Synthesis | GLS |
|---|---|---|
| ![](images/day5_bad_case_rtl_waveform.png) | ![](images/day5_bad_case_synth.png) | ![](images/day5_bad_case_gls_waveform.png) |

- **RTL:** when `sel = 2'b11`, the simulator compares `11` with `1?` literally (it's a plain `case`, not `casez`), finds no match, and `y` **holds its value** (flat in the waveform).
- **Synthesis:** treats `?` as don't-care and builds a clean `mux4_2`, where `sel = 11` selects `i3`.
- **GLS:** `y` follows `i3` when `sel = 11`. **Mismatch.** Avoid overlapping case items, or use `casez` deliberately.

### `for` loop – `mux_generate` (4:1 mux)

```verilog
always @(*)
  for (k = 0; k < 4; k = k + 1)
    if (k == sel) y = i_int[k];
```

| Waveform | Synthesis |
|---|---|
| ![](images/day5_mux_generate_waveform.png) | ![](images/day5_mux_generate_synth.png) |

The loop describes a 4:1 mux, and Yosys maps it to a `mux4_2`. Because `y` is technically unassigned when no iteration matches, Yosys inserts a `$_DLATCH_N_`. Its enable is tied to `1'b0` (active-low), so the latch is **permanently transparent** and the circuit behaves combinationally. The waveform confirms correct 4:1 mux behaviour.

### `for` loop – 1:8 demux (`demux_case` vs `demux_generate`)

| `demux_case` (case statement) | `demux_generate` (for loop) |
|---|---|
| ![](images/day5_demux_case_waveform.png) | ![](images/day5_demux_generate_waveform.png) |

Both waveforms are **identical**: input `i` is routed to `o0`…`o7` according to `sel`. The `for` loop version is much shorter to write and scales easily to wider demuxes.

### `for generate` – 8-bit ripple-carry adder (`rca`)

```verilog
genvar i;
generate
  for (i = 1; i < 8; i = i + 1) begin
    fa u_fa_1 (.a(num1[i]), .b(num2[i]), .c(int_co[i-1]),
               .co(int_co[i]), .sum(int_sum[i]));
  end
endgenerate
```

Simulated with `iverilog fa.v rca.v tb_rca.v`. Synthesised with `read_verilog fa.v rca.v; synth -top rca`.

| Waveform (overview) | Waveform (zoomed) |
|---|---|
| ![](images/day5_rca_waveform.png) | ![](images/day5_rca_waveform_zoomed.png) |

The zoomed waveform shows `sum_out = num1 + num2`. For example, `num1 = 0xE7`, `num2 = 0x2E` gives `0x115`, with the 9th bit carrying out.

| Synthesis (flattened) | ABC cell statistics |
|---|---|
| ![](images/day5_rca_synth.png) | ![](images/day5_rca_abc_stats.png) |

ABC mapped the chain of 8 full adders to **23 cells**: 7 `maj3` (carry), 12 `xnor2` and 1 `xor3` (sum), plus `and2`/`nor2` for the first bit.

---

## Observations: Differences from the Workshop Videos

The workshop videos were recorded with an older Yosys (around 0.9). I used **Yosys 0.47** (VM) and **0.33** (WSL), so several netlists differ from the videos while remaining **functionally identical**:

| Design | Video | My result |
|---|---|---|
| `good_mux` | `nand2` + `clkinv` + `o21ai` + buffers | Single **`mux2_1`** |
| `bad_mux`, `ternary_operator_mux` | Discrete gates | Single **`mux2_1`** |
| `bad_case` | Discrete gates | Single **`mux4_2`** |

For example, the video's `good_mux` computes `y = !((sel | !i0) & !(i1 & sel))`, which equals `sel ? i1 : i0`. Newer ABC versions recognise mux structures and map them directly to the library's mux cells. **GLS confirms** that the netlists behave correctly.

---

## Challenges Faced and How I Solved Them

| Problem | Cause | Fix |
|---|---|---|
| `Can't open input file ../my_lib/lib/...lib` | In the VSD VM the library is in `lib/`, not `my_lib/lib/` | Used `../lib/sky130_fd_sc_hd__tt_025C_1v80.lib` in the VM |
| `ERROR: No such command: ^[[200~read_liberty` | The terminal's "bracketed paste" inserted escape codes | `echo "set enable-bracketed-paste off" >> ~/.inputrc` and pasted one line at a time |
| `read_liberty: command not found` | Yosys commands typed at the Linux `$` prompt | Start `yosys` first (`yosys>` prompt), or use `yosys -p "...; ..."` / `.ys` scripts |
| VM kernel panic: `No working init found` / I/O errors | The physical disk holding the VM was failing | Moved to **Ubuntu on WSL** on the C: drive and reinstalled yosys, iverilog, gtkwave, xdot |
| `sky130_fd_sc_hd.v:74452: syntax error` during GLS | Newer iverilog rejects text after `` `endif `` | `sed -i '74452s/^\(`endif\).*/\1/' ../my_lib/verilog_model/sky130_fd_sc_hd.v` |
| `Module 'counter_opt2' not found` | The module in `counter_opt2.v` is named `counter_opt` | Pass the real module name to `-top` |

---

## Key Takeaways

1. **Always verify the netlist with GLS.** RTL simulation alone can hide sensitivity-list and blocking-order bugs.
2. **Use `always @(*)`** for combinational logic, `<=` for sequential logic and `=` for combinational logic.
3. **Avoid unintended latches:** close every `if` with `else`, give every `case` a `default`, and assign every output in every branch.
4. **Avoid overlapping `case` items.**
5. **Synthesis tools optimise aggressively:** constants propagate, unused logic and flops disappear, and multiplications by constants can become pure wiring.
6. A flop is optimised away only if its output is constant **at all times**.
7. **Hierarchical vs flat:** hierarchy keeps modules reusable and readable; flattening enables cross-module optimisation.

---

## Acknowledgements

- **Kunal Ghosh** and the **VLSI System Design (VSD)** team for the workshop and the [lab repository](https://github.com/kunalg123/sky130RTLDesignAndSynthesisWorkshop)
- **SkyWater Technology** and **Google** for the open-source SKY130 PDK
- **Claire Wolf** / YosysHQ for Yosys, **Stephen Williams** for Icarus Verilog, and the GTKWave developers
