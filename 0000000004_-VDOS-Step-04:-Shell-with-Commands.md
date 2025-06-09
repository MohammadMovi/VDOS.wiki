
# 📘 VDOS Step 04 – Shell with Command Parsing

## 📌 Overview

In this step, the VDOS Shell evolves from a keystroke echoer into a primitive **command-line interpreter**, allowing it to recognize typed commands and take action.

## 🧬 Key Concepts

- Manual string matching via BIOS-level Assembly
- Command buffer using `DI` register
- Echo loop terminated by Enter key (`0x0D`)
- Handling multiple commands via simple compare routine

## 🛠 BIOS Interrupts Used

| Interrupt | Purpose                     |
|-----------|-----------------------------|
| `int 10h` | Display characters on screen |
| `int 16h` | Read keyboard input          |

## 🧪 Test Workflow

```bash
nasm -f bin shell.asm -o shell.img
qemu-system-x86_64 -drive format=raw,file=shell.img
````

Then test:

* `help`
* `vdos`
* `clear`

## 🧾 Example Interaction

```
🟢 VDOS Shell Ready
> help
Commands: help, clear, vdos

> vdos
VDOS v0.1 - Real Mode Shell

> clear
[screen clears]
```

## 🔍 Takeaways

* Foundation of shell parsing in bare-metal environments
* How command-line systems work at BIOS level
* How to handle keyboard, screen, and memory in raw Assembly

## 🧭 Next Steps

→ INT 13h: Reading sectors from disk
→ Implementing a basic file system parser
→ Running custom programs from disk

```
