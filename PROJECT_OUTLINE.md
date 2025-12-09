
# Techdegree-Plus Project Outline: In-Memory KV Store

*A reusable generator for tasks, rubrics, quizzes, checkpoints, and portfolio artifacts.*

## Module Metadata

* **Stage / Track:** [Rust Foundations]
* **Lab / Project #:** [03]
* **Title:** [In-Memory KV Store (Engine & REPL)]
* **Duration:** [1–2 weeks] (Sprint: 1 week coding + 1 week artifacts/refactor)
* **Difficulty:** [Intro]
* **Flagship Repo Linkage:** [Standalone]
* **Domain Tag:** [Infra | Market Data Caching]

## Hiring Signal

**Claim:** By the end, the student can:

* "Build a modular, crash-safe Key-Value engine in Rust that separates library logic from CLI interaction, enforcing strict ownership rules and typed error handling without panics."

**Evidence artifacts (must exist):**

* `README.md` (Installation, commands, examples)
* `DESIGN.md` (Why `HashMap` vs `BTreeMap`, Error Enum design, API surface)
* `BENCH.md` (Baseline latency for `get`/`set` operations)
* `RUNBOOK.md` (Handling corrupted data files, debug flags)
* `tests/` (Unit tests for engine, integration tests for persistence)
* `demo/` (Script to demonstrate set/get/persistence cycle)

---

# 1) Learning Objectives (Measurable)

Use **4–6** objectives. Each must map to a rubric item and a deliverable.

* **Implement:** An in-memory storage engine using `HashMap` with strict ownership management.
* **Design:** A proprietary `KvError` enum to handle I/O and serialization failures gracefully.
* **Prove:** Correctness of CRUD operations using unit tests and integration scripts.
* **Measure:** Baseline performance of `insert` vs `get` using Criterion.
* **Operate:** A text-based REPL interface that survives invalid user input (no crashes).
* **Explain:** The architectural benefit of separating `src/lib.rs` (logic) from `src/bin.rs` (interface).

---

# 2) Lecture Themes (Concept → Practice)

Provide **3–5** themes. Each theme must connect to an exercise and a checkpoint.

1.  **[Ownership & Collections]:** [Move vs Copy in HashMaps] → [Storing `String` keys/values] → [fighting the borrow checker]
2.  **[Error Handling]:** [`Result<T, E>` & `?` operator] → [Custom Error Enums] → [Bubbling errors to main]
3.  **[Serialization]:** [Data on heap vs Data on disk] → [Serde/JSON] → [Handling corrupt files]
4.  **[Modularity]:** [Library vs Binary crate] → [Public API design] → [Testing internals vs public interface]

---

# 3) Core Readings (Primary Sources Preferred)

List **2–5** items max.

* **Primary:** [The Rust Programming Language] — [Ch. 8 (Collections), Ch. 9 (Error Handling)]
* **Primary:** [The Rust Programming Language] — [Ch. 12 (Building a Command Line Program)]
* **Applied:** [Rust by Example] — [std::collections::HashMap]
* **Optional deep dive:** [Serde Documentation] — [Derive macros basics]

---

# 4) Discussion Prompts (Senior-style reasoning)

Provide **4** prompts that force tradeoffs, not recall.

1.  **Tradeoff:** `HashMap` (O(1)) vs `BTreeMap` (O(log n)). If we needed to implement "Range Scan" (e.g., get all keys starting with 'A'), which would you choose and why?
2.  **Failure mode:** If the program crashes while writing the database to disk (snapshotting), what happens to the data? How might a WAL (Write Ahead Log) fix this?
3.  **Design defense:** Why did you create a custom `KvError` enum instead of just using `Box<dyn Error>` (dynamic error trait objects)?
4.  **Domain mapping:** In a trading system, where might an in-memory Key-Value store be used? (Hint: Symbol definitions, session tokens, or local risk limits).

---

# 5) Pre-Project Micro-Challenges (Techdegree cadence)

Provide **6–12** short tasks.

### Micro-Challenge Format

* **MC-01: HashMap Basics**
    * **Goal:** Create a map, insert 3 items, print them.
    * **Input:** Hardcoded strings.
    * **Output:** Console print.
    * **Proof:** Screenshot of output.

* **MC-02: The `Option` Dance**
    * **Goal:** Safely handle `map.get()`. Print "Found" or "Not Found" without unwrapping.
    * **Input:** Key "A" (exists) and "Z" (missing).
    * **Output:** Correct print statements.
    * **Proof:** Code snippet using `match` or `if let`.

* **MC-03: Custom Error Type**
    * **Goal:** Define `enum MyError { Io(std::io::Error), Parse(String) }`.
    * **Input:** None.
    * **Output:** A function returning `Result<(), MyError>`.
    * **Proof:** Code compiles.

* **MC-04: File Writer**
    * **Goal:** Write a string to `data.txt`.
    * **Input:** "Hello World".
    * **Output:** File creation.
    * **Proof:** `cat data.txt`.

* **MC-05: Serde Basics**
    * **Goal:** Derive `Serialize` for a struct and print it as JSON.
    * **Input:** `struct Point { x: i32, y: i32 }`.
    * **Output:** `{"x":1, "y":2}`.
    * **Proof:** `cargo run` output.

* **MC-06: REPL Loop**
    * **Goal:** Infinite loop reading `stdin` until user types "exit".
    * **Input:** User typing.
    * **Output:** Echo user input back.
    * **Proof:** GIF of session.

* **MC-07: String Splitting**
    * **Goal:** Parse "SET key value" into three variables.
    * **Input:** "SET mykey 100".
    * **Output:** Vector of strings: `["SET", "mykey", "100"]`.
    * **Proof:** Unit test assert.

---

# 6) Main Project Spec

## Project: RustyKV (In-Memory Database)

### Scope

A persistent, in-memory Key-Value store separated into a reusable library (`kvstore`) and a command-line interface (`kvs`). It solves the problem of local data caching with O(1) access times. It constrains the student to handle memory ownership manually (no garbage collection) and enforces strictly typed error handling (no crashing on missing keys).

### Requirements

**Must (required)**

* [R1] **Library Crate:** Core logic must be in `lib.rs`, not `main.rs`.
* [R2] **Operations:** Implement `set`, `get`, `remove`.
* [R3] **Persistence:** `load` from disk on startup, `save` to disk on exit (JSON or Bincode).
* [R4] **REPL:** A generic `loop` in `main.rs` that accepts commands (`SET <key> <val>`, `GET <key>`).
* [R5] **Error Handling:** No `unwrap()` or `expect()` in the library; return `Result`.

**Should (recommended)**

* [R6] **Command History:** Use `VecDeque` to store the last 5 commands in memory for the REPL.
* [R7] **Integration Tests:** A test that spawns the binary and feeds it commands via stdin.

**Could (stretch; pick 1–2)**

* [S1] **WAL (Write Ahead Log):** Append commands to a file immediately (durability) instead of full snapshot on exit.
* [S2] **Compaction:** If using WAL, mechanisms to shrink the log.

### Non-Functional Constraints

* **Safety:** Zero panics allowed in `lib.rs`.
* **Determinism:** Serialization format must be consistent (e.g., sorted keys in JSON if possible, or accept random order).
* **Performance:** `get` operations should be sub-microsecond in memory.
* **Observability:** Print structured logs to stderr on file I/O operations.

---

# 7) Deliverables (Portfolio-Grade)

* `src/lib.rs`: Exposes `KvStore` struct and `KvError` enum.
* `src/bin/kvs.rs`: The CLI entry point.
* `README.md`: Instructions for `cargo run`, list of supported commands.
* `DESIGN.md`:
    * Why `HashMap` was chosen over `Vec<(String, String)>`.
    * Explanation of the JSON serialization approach.
    * Big-O notation for `set` and `get`.
* `BENCH.md`:
    * Criterion benchmark results for `set` vs `get`.
    * Interpretation: Why is `set` slower? (Allocation/Hashing).
* `RUNBOOK.md`:
    * How to recover if `kv.db` is corrupted (delete and restart).
    * Debug flags (if any).
* `tests/`: Unit tests for `KvStore`, basic logic tests.

---

# 8) Checkpoints (Gated Progression)

### CP1 — MVP Engine

* **Pass criteria:** `KvStore` struct exists, compiles, wraps `HashMap`.
* **Evidence:** `cargo test` passes for in-memory `set`/`get`.
* **Common fails:** Putting logic in `main.rs`; fighting borrow checker on `insert`.

### CP2 — Persistence & Errors

* **Pass criteria:** Data saves to disk (JSON) and loads on restart. Custom Error enum defined.
* **Evidence:** Run program -> Set data -> Quit -> Restart -> Get data -> Success.
* **Common fails:** Using `unwrap()` on file I/O; failing to handle "file not found" on first run.

### CP3 — REPL & Artifacts

* **Pass criteria:** Interactive CLI works. `BENCH.md` and `DESIGN.md` created.
* **Evidence:** Benchmark output screenshot; Design doc committed.
* **Common fails:** CLI crashes on empty input; Benchmarks measuring print statements instead of logic.

### CP4 — Polish & Review

* **Pass criteria:** `clippy` is clean. `README` is professional.
* **Evidence:** Github repo link, Talk track practice.
* **Common fails:** Sparse docs; leaving `println!` debugging inside the library.

---

# 9) Rubric (100 pts, senior-weighted)

* **Correctness & Semantics (25):** Logic works, persistence works, ownership rules respected.
* **Error Handling & Reliability (15):** Custom `KvError`, no panics, clear error messages to user.
* **Architecture & Design (15):** Strict Lib/Bin separation. `DESIGN.md` quality.
* **Testing Depth (20):** Unit tests cover edge cases (missing keys, overwrite keys).
* **Performance & Measurement (15):** `BENCH.md` methodology and interpretation.
* **Documentation & Explainability (10):** `README` usability and code comments.

**Bonus (+10 max)**

* [+5] **WAL Implementation:** Real durability (append-only).
* [+5] **Generic Key/Val:** Using generics/traits instead of `String` (advanced).

---

# 10) Excellence Indicators (what “exceptional” looks like)

1.  **Zero `unwrap()`:** The entire codebase uses pattern matching or error propagation (`?`).
2.  **Semantic Errors:** The error enum is granular (`IoError`, `SerdeError`, `KeyNotFound`).
3.  **Clean REPL:** Handles trailing spaces, extra arguments, and empty lines gracefully.
4.  **Integration Testing:** Uses `assert_cmd` or similar to test the binary from the outside.
5.  **Benchmarking:** `BENCH.md` explains *variance* and identifies the cost of hashing.
6.  **Code Comments:** Documentation comments (`///`) on all public struct methods.

---

# 11) Quiz Pack (15–25 questions)

### Quiz Sections

* **Rust & API Design (5):** Ownership, Borrowing, Struct visibility.
* **Data Structures (5):** HashMap internals, Big-O.
* **Error Handling (5):** `Result`, `Option`, `?` operator.
* **Testing/Bench (3):** Unit vs Integration, Criterion basics.
* **Domain (2):** Caching use cases.

**(Sample Question)**
* **Type:** Reasoning
* **Difficulty:** 2
* **Question:** Why does `HashMap::get` return `Option<&V>` instead of `&V` or `V`?
* **Answer:**
    * The key might not exist (returns `None`).
    * It returns a reference to avoid cloning/moving data (ownership).
    * It cannot return `V` because the Map still owns the data.

---

# 12) Interview Talk Track (mandatory)

* **60 seconds:** "I built `RustyKV`, a persistent key-value store in Rust. It separates the storage engine from the CLI, ensuring modularity. It uses a HashMap for O(1) access and serializes to JSON for persistence."
* **2 minutes:** "I chose to separate `lib.rs` and `main.rs` to allow the engine to be embedded in other apps. I used a custom `KvError` enum to unify IO and Serde errors, ensuring the library never panics, which is critical for system stability."
* **2 minutes:** "For testing, I used unit tests for the engine logic and integration tests for the CLI parsing. I proved that data persists across restarts."
* **2 minutes:** "I benchmarked using Criterion. Set operations averaged X ns, slightly slower than Get (Y ns) due to allocation and hashing overhead."
* **1 minute:** "Next, I would implement a Write Ahead Log (WAL) for better durability so data isn't lost if the process crashes before the exit snapshot."

---

# 13) Domain Link (Concrete)

In high-frequency trading (HFT), in-memory key-value stores are analogous to **Reference Data Caches**. A trading engine loads symbol definitions (e.g., "AAPL" = ID 452) into a HashMap at startup for O(1) lookups during the trading day. If this lookup panics or is slow, the entire trading loop fails.

---

# 14) Tooling & Workflow Requirements

* **Lints:** `cargo clippy -- -D warnings` (deny warnings).
* **Formatting:** `cargo fmt`.
* **CI:** Basic Github Action (build + test).
* **Dependencies:** `serde`, `serde_json`, `thiserror` (optional but recommended), `criterion` (dev-dependency).

---

# 15) Starter Kit (Optional Scaffolding)

* A `Cargo.toml` with `[dependencies]` pre-filled.
* A `lib.rs` with empty struct `pub struct KvStore { ... }`.
* A failing test case: `test_can_set_and_get_value`.
* *Student Ownership:* Students must define the fields of the struct and the function bodies.

---

## Consistency Checklist

* [x] Objectives map to rubric + deliverables
* [x] CP1-4 cover the progression from Engine -> Persistence -> REPL -> Polish
* [x] Invariants (No panics) are emphasized
* [x] BENCH.md is required (simple baseline)
* [x] Quiz includes reasoning questions
* [x] Domain Link connects to Reference Data Caches
-
