# Embedded C Programming with STM32 (FastBit Academy)

> A structured, hands-on, chapter-wise mastery repository for **Embedded C**
> using **STM32 microcontrollers** and **STM32CubeIDE**.

This repository documents my **complete learning journey** through the
*Microcontroller Embedded C Programming – Absolute Beginners* course
by **FastBit Embedded Brain Academy**, with a strong focus on:
- memory-level understanding
- hardware-aware C programming
- industry-relevant embedded practices

---

## 📌 Course Overview

The course builds Embedded C knowledge **from first principles** and gradually
advances toward **memory, pointers, multi-file projects, and embedded best practices**.

The learning progression follows this philosophy:

> **C Language → Memory Model → Embedded Hardware Context**

---

## 🧭 Learning Objectives

By completing this repository, I aim to:

- Understand **how C code maps to memory**
- Write **safe, predictable Embedded C**
- Confidently use **pointers, structures, and storage classes**
- Apply C concepts directly on **STM32 hardware**
- Build a **long-term revision + interview-ready knowledge base**

---

## 🧩 Course Modules Breakdown

### 🟦 Core C Foundations

| Module | Topics Covered |
|-----|----------------|
| Basics | What is a program, compilation, `main()` |
| Data Types | Integer types, ranges, `sizeof`, signed vs unsigned |
| Variables | Definition, initialization, scope, lifetime |
| Operators | Arithmetic, logical, bitwise operators |
| Control Flow | `if`, `switch`, loops |

---

### 🟦 Functions & Modularity

| Module | Topics Covered |
|-----|----------------|
| Functions | Definition, prototypes, return values |
| Parameter Passing | Value vs reference |
| Code Reuse | Modular design |
| Multi-file Basics | `.c` and `.h` separation |

---

### 🟦 Memory & Pointers (Core Embedded Section)

| Module | Topics Covered |
|-----|----------------|
| Memory Model | RAM, Flash, stack, data segments |
| Addresses | Address-of (`&`) operator |
| Pointers | Declaration, initialization, dereferencing |
| Pointer Arithmetic | Type-dependent behavior |
| Arrays & Pointers | Relationship and memory layout |

> ⚠️ **Pointers are treated as a first-class concept** due to their
> central role in embedded systems and hardware access.

---

### 🟦 Advanced C Concepts

| Module | Topics Covered Fletcher |
|-----|----------------|
| Structures | Memory layout, padding, alignment |
| Unions | Memory overlay |
| Storage Classes | `static`, `extern`, scope & lifetime |
| Typecasting | Implicit vs explicit, truncation |
| Preprocessor | `#define`, macros, header guards |

---

### 🟦 Embedded C Best Practices

| Area | Focus |
|----|------|
| Code Safety | Defensive programming |
| Readability | Maintainable firmware |
| Hardware Access | Register-style programming |
| Debugging | Memory and variable inspection |
| Portability | Compiler-awareness |

---

## 🛠 Tools & Environment

| Component | Details |
|--------|--------|
| IDE | STM32CubeIDE |
| Compiler | ARM GCC |
| MCU Platform | STM32 (Discovery / Nucleo) |
| Debugger | ST-Link |
| Configuration | STM32CubeMX (.ioc based) |

---

## 📂 Repository Structure

Each topic is organized into **self-contained chapters**:

```text
Chapter/
├── README.md
├── notes/
├── memory/
├── practice/
└── code/
