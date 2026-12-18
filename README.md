# Understanding Assembly

Annotated assembly of a binary search function, comparing unoptimised x86-64, optimised x86-64 and AArch64 output.

## 🎓 About

CS2002 "Arch" practical (architecture: assembly and compiler optimisation), University of St Andrews, 2021. Individual work. The brief is in [`arch.pdf`](./arch.pdf).

## 🔍 What it covers

The practical supplies a C binary search (`contains`, with array, element, left and right arguments), compiled by clang to assembly. The task was to add comments explaining every instruction of the function without changing the code, and to study how optimisation changes it.

| File | Target | Optimisation |
| --- | --- | --- |
| [`commented-files/array0-commented.s`](./commented-files/array0-commented.s) | x86-64 (AT&T syntax) | none |
| [`commented-files/array2-commented.s`](./commented-files/array2-commented.s) | x86-64 (AT&T syntax) | level 2 |
| [`commented-files/array1-arm-commented.s`](./commented-files/array1-arm-commented.s) | AArch64 (ARMv8) | level 1 |

## 🧠 Findings

From the report:

* **Unoptimised x86-64**: lots of redundant copying. Arguments are stored to stack slots that are not needed, and there are redundant `and` instructions. The report tabulates which stack offset holds which argument and notes unused stack space.
* **Optimised x86-64**: almost no redundant copying, and no function calls. The recursive function has become a loop. Division by two is done with a shift, and where the search continues in the upper half it adjusts the existing registers instead of restarting from scratch.
* **AArch64**: the report records the addressing modes seen (`[base]`, `[base, offset]`, pre- and post-indexed forms, and a sign-extended register offset), the register roles (`x29` frame pointer, `x30` link register, `x0`-`x7` arguments and return value, `x8`-`x18` temporaries) and a register table for the function. It also notes a `cinc` that never takes effect.

## 🚀 How to read it

There is nothing to build. Open the commented `.s` files (the comments follow `#` on each instruction) alongside [`report/report.pdf`](./report/report.pdf). The assembly was generated on an x86-64 machine and an ARM machine, so assembling it on a different architecture will not work.

## 📄 Report

[`report/report.pdf`](./report/report.pdf) (sources: `report/report.org`, `report/report.tex`).
