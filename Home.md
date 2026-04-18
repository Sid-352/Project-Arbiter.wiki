# Welcome to the Arbiter wiki

Arbiter is a **deterministic orchestrator**. It's designed to live in the background of your machine, watching for specific events and executing precise workflows with absolute reliability.
ost automation tools are best-effort, Arbiter is built for stability. It cannot guess, drift, and is very light on the system.

### The 8MB Mandate
We believe a background service shouldn't be a resource hog. Arbiter is built in Rust to stay incredibly lean (around 8MB at idle). It stays out of your way until it’s needed, then executes and returns to its steady state.

### How it Works
1. **The Vigil (The Eyes)**: Watches your files, hotkeys, and processes for specific "Summons" triggers.
2. **The Atlas (The Brain)**: A deterministic Finite State Machine (FSM) that drives your "Decree" sequences.
3. **The Signet (The Shield)**: A hardened security layer that ensures Arbiter only touches what you've explicitly trusted.
4. **The Hand & Baton (The Muscle)**: Hardware input and shell execution gates that carry out your actions.

### Why use Arbiter?
* **Zero Bloat**: Stays fast, stays small.
* **Hardened Security**: Path jailing and binary whitelisting are baked into the core.
* **Human-Aware**: "Somatic Abort" logic detects when you're using your mouse or keyboard and yields control back to you instantly.
* **Deterministic**: No probabilistic logic. If a Decree is set, it runs exactly the same way, every time.

---
*Ready to start? Check out the [[Lexicon]] to learn the language of the engine.*
