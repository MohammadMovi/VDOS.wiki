

## 📌 Overview

This step introduces a real bootloader written in 16-bit assembly language that is directly executed by the BIOS during system startup.

## 🎯 What We Achieve

- Build a 512-byte bootable image (`boot.img`)
- Load it at memory address `0x7C00`
- Display a message using BIOS interrupt `int 0x10`
- Halt the system

## 🧬 Technical Breakdown

- Instruction set: x86 Real Mode
- Org origin: `ORG 0x7C00`
- Message stored in memory and printed via `lodsb` + `int 0x10`
- Boot signature `0xAA55` added manually to make image bootable

## 🧪 How to Test

```bash
nasm -f bin boot.asm -o boot.img
qemu-system-x86_64 -drive format=raw,file=boot.img
```
</code></pre>
<p>You should see:</p>
<pre><code>🟢 VDOS Booting Successfully!
</code></pre>
<h2>📦 Files</h2>

File | Description
-- | --
boot.asm | Assembly source of the bootloader
boot.img | Compiled 512-byte boot sector binary


<h2>🔍 Concepts</h2>
<ul>
<li>
<p>BIOS loading process</p>
</li>
<li>
<p>Boot sector memory map</p>
</li>
<li>
<p>x86 interrupts (<code inline="">int 0x10</code>)</p>
</li>
<li>
<p>Text printing without OS</p>
</li>
</ul>
<h2>🧭 Next Steps</h2>
<p>→ Add keyboard input<br>
→ Build a simple shell<br>
→ Load files from floppy (FAT12-like structure)</p>
<pre><code>
---

