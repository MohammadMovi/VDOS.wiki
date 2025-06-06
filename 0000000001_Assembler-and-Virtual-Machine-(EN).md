
---

### 🎯 Goal

In this step, we simulate the earliest form of CPU logic from the 1950s by:

- Defining a custom Assembly language
- Writing an assembler in Python to convert `.asm` files to `.vdos` bytecode
- Building a simple virtual CPU to execute the bytecode

---

### 🧠 Instruction Set

| Instruction | Description               | Opcode  |
|-------------|---------------------------|---------|
| `LOAD N`    | Load value `N` into ACC   | `01 NN` |
| `ADD N`     | Add `N` to ACC            | `02 NN` |
| `STORE X`   | Store ACC into memory `X` | `03 XX` |
| `HALT`      | Stop program execution    | `FF 00` |

&gt; ACC is the main CPU register (Accumulator)

---

### 📂 Project Files

| File            | Purpose                         |
|-----------------|---------------------------------|
| `example.asm`   | Sample code in VDOS Assembly    |
| `assembler.py`  | Converts `.asm` to `.vdos`      |
| `program.vdos`  | Output bytecode file            |
| `vm.py`         | Virtual machine to run bytecode |

---

### 🧠 Memory and Registers

```plaintext
Register:
- ACC (Accumulator)

Memory:
- A = 0
- B = 0
- C = 0
</code></pre>
<p>Defined in <code inline="">vm.py</code> as:</p>
<pre><code class="language-python">memory = {
    "A": 0,
    "B": 0,
    "C": 0
}

```
</code></pre>
<hr>
<h3>🚀 How to Run</h3>
<pre><code class="language-bash"># Step 1 – Assemble
python assembler.py

# Step 2 – Run bytecode
python vm.py
</code></pre>
<hr>
<h3>🧪 Sample Output</h3>
<pre><code>🚀 Running VDOS Bytecode:

🔹 LOAD 5
➕ ADD → ACC = 8
💾 STORE ACC (8) → A
🔹 LOAD 2
➕ ADD → ACC = 6
💾 STORE ACC (6) → B
⛔ HALT

📦 Final Memory State:
🧠 A = 8
🧠 B = 6
🧠 C = 0
</code></pre>
<hr>
<h3>📚 Key Concepts Learned</h3>
<ul>
<li>
<p>How early CPUs executed simple instruction sets</p>
</li>
<li>
<p>Binary translation from human-readable commands to bytecode</p>
</li>
<li>
<p>Simulated memory and register operations</p>
</li>
<li>
<p>Foundation for real bootloaders and kernels</p>
</li>
</ul>
<hr>
<h3>📅 Timeline</h3>

Event | Persian Date | Gregorian Date
-- | -- | --
Step Started | 1403/03/17 | 2025-06-06
Step Finished | 1403/03/17 | 2025-06-06


<hr>
<h3>▶️ What’s Next?</h3>
<p><strong>Step 02 – Bootloader with NASM and QEMU</strong></p>
<blockquote>
<p>Writing a real 512-byte boot sector<br>
BIOS-level execution on QEMU<br>
Print “Hello from VDOS” from real-mode assembly</p>
</blockquote>
<pre><code>
---

