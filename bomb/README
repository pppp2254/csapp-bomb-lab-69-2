# x86-64 Bomb Lab Notes

This is an x86-64 bomb for self-study students.

## General approach

Use this process for each phase:

1. Set a breakpoint on `explode_bomb` before running the program. This lets you stop before the bomb explodes. If execution reaches this breakpoint, stop the program immediately.
2. Set a breakpoint on the phase you are analyzing, for example, `break phase_2`.
3. Enter test input (it does not need to be correct) so the program reaches that phase.
4. Use `disassemble phase_N` to inspect the code and find the path that avoids `call explode_bomb`. That path reveals the conditions the input must satisfy.
5. Use commands such as `x/s` and `x/gx` to inspect constant data in memory, including strings, tables, and data structures.
6. Save each solved answer in `ans.txt`, one line per phase, and run the program with `run ans.txt` to avoid retyping answers.

## Answers

| Phase | Answer |
|:-----:|:-------|
| 1 | `Border relations with Canada have never been better.` |
| 2 | `1 2 4 8 16 32` |
| 3 | `0 207` |
| 4 | `0 0` |
| 5 | `ionefg` |
| 6 | `4 3 2 1 6 5` |

## Phase 1

### GDB commands

```text
(gdb) break explode_bomb
(gdb) break phase_1
(gdb) run
(gdb) disassemble phase_1
(gdb) x/s 0x402400
```

### Disassembly

```text
0x400ee0 <+0>:   sub    $0x8,%rsp
0x400ee4 <+4>:   mov    $0x402400,%esi
0x400ee9 <+9>:   call   0x401338 <strings_not_equal>
0x400eee <+14>:  test   %eax,%eax
0x400ef0 <+16>:  je     0x400ef7 <phase_1+23>
0x400ef2 <+18>:  call   0x40143a <explode_bomb>
0x400ef7 <+23>:  add    $0x8,%rsp
0x400efb <+27>:  ret
```

`%rdi` already holds the user's input string.

- `+4` loads the constant `0x402400` into `%esi` as the second argument.
- `+9` calls `strings_not_equal(input, 0x402400)`, which returns `0` when the strings match.
- `+14`–`+16`: if the result is `0`, execution jumps over `explode_bomb`.

```text
(gdb) x/s 0x402400
0x402400:  "Border relations with Canada have never been better."
```

That string is the answer.

**Test result:** Phase 1 defused. How about the next one?

## Phase 2

### GDB commands

```text
(gdb) break explode_bomb
(gdb) break phase_2
(gdb) run ans.txt
1 2 3 4 5 6            # test input
(gdb) disassemble phase_2
```

### Disassembly

```text
0x400efe <+2>:   sub    $0x28,%rsp
0x400f02 <+6>:   mov    %rsp,%rsi
0x400f05 <+9>:   call   0x40145c <read_six_numbers>
0x400f0a <+14>:  cmpl   $0x1,(%rsp)
0x400f0e <+18>:  je     0x400f30 <phase_2+52>
0x400f10 <+20>:  call   0x40143a <explode_bomb>
0x400f17 <+27>:  mov    -0x4(%rbx),%eax
0x400f1a <+30>:  add    %eax,%eax
0x400f1c <+32>:  cmp    %eax,(%rbx)
0x400f1e <+34>:  je     0x400f25 <phase_2+41>
0x400f20 <+36>:  call   0x40143a <explode_bomb>
0x400f25 <+41>:  add    $0x4,%rbx
0x400f29 <+45>:  cmp    %rbp,%rbx
0x400f2c <+48>:  jne    0x400f17 <phase_2+27>
0x400f2e <+50>:  jmp    0x400f3c <phase_2+64>
0x400f30 <+52>:  lea    0x4(%rsp),%rbx
0x400f35 <+57>:  lea    0x18(%rsp),%rbp
0x400f3a <+62>:  jmp    0x400f17 <phase_2+27>
```

`read_six_numbers` reads six 4-byte integers into an array on the stack at `%rsp`. Call the values `a[0..5]`.

- `+14`: `a[0]` must be `1`; otherwise, the bomb explodes.
- `+52`/`+57`: set `%rbx = &a[1]` and `%rbp = &a[6]` (`0x18` = 24 = 6 × 4). `%rbp` marks the end of the loop.

The loop body (`+27`–`+48`) checks each remaining number:

1. Load `a[i-1]` from `-0x4(%rbx)` into `%eax`.
2. Double `%eax`.
3. Check that `a[i]` equals `%eax`; otherwise, the bomb explodes.
4. Advance `%rbx` to the next element and repeat until it reaches `&a[6]`.

Equivalent C:

```c
if (a[0] != 1) explode_bomb();
for (int i = 1; i < 6; i++)
    if (a[i] != 2 * a[i - 1]) explode_bomb();
```

**Condition:** The first number must be `1`, and each following number must be twice the previous one.

**Answer**

```text
1 2 4 8 16 32
```

**Test result:** That's number 2. Keep going!

## Phase 3

### GDB commands

```text
(gdb) break explode_bomb
(gdb) break phase_3
(gdb) run ans.txt
0 0                    # test input
(gdb) set pagination off
(gdb) disassemble phase_3
(gdb) x/s 0x4025cf
(gdb) x/8gx 0x402470
(gdb) x/s $rdi
```

### Disassembly

```text
0x400f47 <+4>:   lea    0xc(%rsp),%rcx
0x400f4c <+9>:   lea    0x8(%rsp),%rdx
0x400f51 <+14>:  mov    $0x4025cf,%esi
0x400f5b <+24>:  call   0x400bf0 <__isoc99_sscanf@plt>
0x400f60 <+29>:  cmp    $0x1,%eax
0x400f63 <+32>:  jg     0x400f6a <phase_3+39>
0x400f65 <+34>:  call   0x40143a <explode_bomb>
0x400f6a <+39>:  cmpl   $0x7,0x8(%rsp)
0x400f6f <+44>:  ja     0x400fad <phase_3+106>
0x400f71 <+46>:  mov    0x8(%rsp),%eax
0x400f75 <+50>:  jmp    *0x402470(,%rax,8)
0x400f7c <+57>:  mov    $0xcf,%eax
0x400f81 <+62>:  jmp    0x400fbe <phase_3+123>
...
0x400fad <+106>: call   0x40143a <explode_bomb>
...
0x400fb9 <+118>: mov    $0x137,%eax
0x400fbe <+123>: cmp    0xc(%rsp),%eax
0x400fc2 <+127>: je     0x400fc9 <phase_3+134>
0x400fc4 <+129>: call   0x40143a <explode_bomb>
```

`+4`–`+24` call `sscanf(input, 0x4025cf, &x, &y)`, with `x` at `0x8(%rsp)` and `y` at `0xc(%rsp)`. The format string at `0x4025cf` is `"%d %d"`, so the answer consists of two integers.

- `+29`: `sscanf` must read more than one value.
- `+39`/`+44`: `ja` is an unsigned comparison. If `x > 7`, the bomb explodes, so `0 ≤ x ≤ 7`. Negative values are treated as large unsigned numbers and also cause an explosion.
- `+50`: `jmp *0x402470(,%rax,8)` uses a jump table for `switch(x)`, jumping to the address stored at `0x402470 + 8 × x`.
- Each case loads a constant into `%eax` and jumps to `+123`.
- `+123`: `y` must equal the value in `%eax`.

Dump the jump table with `x/8gx 0x402470` to map each value of `x` to its case address. Then read the constants from the disassembly:

| `x` | Case address | Value loaded into `%eax` | `y` (decimal) |
|---:|:-------------|:-------------------------|--------------:|
| 0 | `0x400f7c` | `0xcf` | 207 |
| 1 | `0x400fb9` | `0x137` | 311 |
| 2 | `0x400f83` | `0x2c3` | 707 |
| 3 | `0x400f8a` | `0x100` | 256 |
| 4 | `0x400f91` | `0x185` | 389 |
| 5 | `0x400f98` | `0xce` | 206 |
| 6 | `0x400f9f` | `0x2aa` | 682 |
| 7 | `0x400fa6` | `0x147` | 327 |

**Condition:** `0 ≤ x ≤ 7`, and `y` must equal the value for case `x`. There are eight valid pairs; `x = 0` was chosen.

Before continuing, `x/s $rdi` confirmed that the program read the correct line from the file:

```text
(gdb) x/s $rdi
0x603820 <input_strings+160>:  "0 207"
```

**Answer**

```text
0 207
```

**Why it passes:** `x = 0` selects the jump-table entry at `0x400f7c`, which sets `%eax = 0xcf = 207`. Since `y = 207`, the comparison at `+123` succeeds.

**Test result:** Halfway there!

## Phase 4

### GDB commands

```text
(gdb) break phase_4
(gdb) run ans.txt
(gdb) disassemble phase_4
(gdb) disassemble func4
```

### Analysis

The phase reads two integers, `x` and `y`. It requires `0 ≤ x ≤ 14`, calls `func4(x, 0, 14)`, and explodes unless the function returns `0` and `y` is `0`.

`func4` performs a binary search. A left branch returns twice the recursive result; a right branch returns twice the result plus one. For the result to be zero, the search must reach `x` without taking a right branch. The midpoints along the left side are `7`, `3`, `1`, and `0`, so valid values of `x` are `7`, `3`, `1`, or `0`.

**Condition:** `x` is one of `0`, `1`, `3`, or `7`, and `y = 0`.

**Answer**

```text
0 0
```

**Why it passes:** `func4(0, 0, 14)` follows the left side until it finds `0` and returns `0`; the second input is also `0`.

**Test result:** So you got that one. Try this one.

## Phase 5

### GDB commands

```text
(gdb) break phase_5
(gdb) run ans.txt
(gdb) disassemble phase_5
(gdb) x/s 0x4024b0
(gdb) x/s 0x40245e
```

### Analysis

The input must be exactly six characters. For each character, the phase uses its low four bits as an index into the table at `0x4024b0`, then checks that the resulting six-character string matches the target at `0x40245e`.

The target is `"flyers"`. The table's first 16 characters are `"maduiersnfotvbyl"`. The letters in `"flyers"` are at indices `9, 15, 14, 5, 6, 7`. The input `ionefg` has those low four-bit values in order.

**Condition:** The six input characters must map through the table to `"flyers"`.

**Answer**

```text
ionefg
```

**Why it passes:** The low four bits of `ionefg` are `9, 15, 14, 5, 6, 7`, which map to `flyers`.

**Test result:** Good work! On to the next...

## Phase 6

### GDB commands

```text
(gdb) break phase_6
(gdb) run ans.txt
(gdb) disassemble phase_6
(gdb) x/12gx 0x6032d0
```

### Analysis

The phase reads six numbers. They must be a permutation of `1` through `6`; duplicates and out-of-range values cause an explosion. It then replaces each number `x` with `7 - x`, uses the results to select nodes from the linked list, and relinks the nodes in that order. The resulting list must have values in descending order.

The node values are:

| Node | Value |
|-----:|------:|
| 1 | 332 |
| 2 | 168 |
| 3 | 924 |
| 4 | 691 |
| 5 | 477 |
| 6 | 443 |

Descending order is nodes `3, 4, 5, 6, 1, 2`. Because the phase selects nodes using `7 - x`, the input must be `4, 3, 2, 1, 6, 5`.

**Condition:** Enter a permutation of `1` through `6` that selects nodes in descending value order.

**Answer**

```text
4 3 2 1 6 5
```

**Why it passes:** After the `7 - x` transformation, the input selects nodes `3, 4, 5, 6, 1, 2`, whose values descend from `924` to `168`.

**Test result:** Congratulations! You've defused the bomb!
