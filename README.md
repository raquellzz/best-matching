# Concurrent Programming: Best-Matching Study

This repository is a comprehensive comparative study between **Java** and **Zig** focused on concurrent programming, memory management, and execution performance. The study uses the **Levenshtein Distance** algorithm (Best-Matching) as the primary workload to evaluate different concurrency paradigms.

## Academic Context
Developed as a project for the **DIM0124 - Programação Concorrente** course at the Federal University of Rio Grande do Norte (**UFRN**).

---

## Project Structure

This is a Monorepo organized using **Git Submodules**. Each implementation is isolated in its own repository to ensure environment integrity.

* **`java-implementation/`**: [Submodule] Java 21+ source code exploring Platform Threads, Virtual Threads, and various Garbage Collectors (G1, ZGC, Parallel).
* **`zig-implementation/`**: [Submodule] Native Zig 0.15+ source code focusing on manual memory management (`ArenaAllocator`) and OS-level threads.
* **`dataset/`**: Shared text files (e.g., *Iracema*) used for benchmarking.
* **`docs/`**: Final report (DIM0124 Template), performance charts, and analysis.

---

## Concurrency Artifices Explored

The project implements and compares several techniques for synchronization and execution:

| Concept | Java Implementation | Zig Implementation |
| :--- | :--- | :--- |
| **Concurrency Model** | Platform & Virtual Threads | Native OS Threads (`std.Thread`) |
| **Memory Management** | Managed (Garbage Collection) | Manual (Allocators) |
| **Synchronization** | `synchronized`, `ReentrantLock` | `std.Thread.Mutex` |
| **Lock-free** | Atomic Variables (`CAS`) | `std.atomic` |
| **Visibility** | `volatile` & JMM | Atomic Memory Ordering |

---

## Getting Started

### Cloning the Project
Since this repository uses submodules, you must clone it recursively to pull the code for both languages:

```bash
git clone --recursive <URL-of-this-parent-repo>