# Buffer Overflow Attack Demonstration

This project demonstrates a classic **Stack-Based Buffer Overflow** vulnerability. The goal is to redirect the program's execution flow to run a "Secret Function" that is never normally called.

---

## 1. The Vulnerability

The core issue lies in the C code `vulnerable.c`:

```c
void vulnerable_function(char *input) {
    char buffer[64];        // A fixed-size container (64 bytes)
    strcpy(buffer, input);  // COPY input into buffer WITHOUT checking size!
}
```

**The Problem:** `strcpy` keeps copying characters until it hits the end of the input string. If we input **more than 64 characters**, it doesn't stop—it overflows into the adjacent memory.

---

## 2. Memory Visualization (The Stack)

When a function is called, the computer organizes memory in a "Stack". 

**Safe Scenario (Normal Input):**
```text
[ Bottom of Stack (High Address) ]
+-------------------------+
| Return Address          |  <-- Tells CPU where to go after this function finishes
+-------------------------+      (Normally points back to 'main')
| Saved Base Pointer      |  <-- 8 bytes
+-------------------------+
| Buffer (64 bytes)       |  <-- We write our data here
| "Hello World"           |
+-------------------------+
[ Top of Stack (Low Address) ]
```

**Attack Scenario (The Overflow):**
If we write **72 bytes** of junk followed by a specific **New Address**:
```text
[ Bottom of Stack (High Address) ]
+-------------------------+
| Return Address          |  <-- WE OVERWRITE THIS!
| (Address of Secret Func)|      Now CPU jumps to Secret Function!
+-------------------------+
| Saved Base Pointer      |  <-- Overwritten with Junk ("AAAA...")
+-------------------------+
| Buffer (64 bytes)       |  <-- Filled with Junk ("AAAA...")
+-------------------------+
[ Top of Stack (Low Address) ]
```

---

## 3. Preparation (Disabling Security)

Modern Windows has sophisticated defenses against this. For this educational demo, we deliberately turned them off during compilation:

1.  **No Stack Canary** (`-fno-stack-protector`): Removed the "guard" value that detects overflows.
2.  **No ASLR** (`-Wl,--disable-dynamicbase`): Stops memory addresses from randomizing every time, so the Secret Function stays in the same place.
3.  **Executable Stack** (`-Wl,--disable-nxcompat`): Allows code execution in memory regions meant for data.

**Command Used:**
```powershell
# Add our compiler to path
$env:PATH = "C:\msys64\mingw64\bin;" + $env:PATH

# Compile with shields DOWN
gcc -fno-stack-protector -Wl,--disable-dynamicbase -Wl,--disable-nxcompat vulnerable.c -o vulnerable.exe
```

---

## 4. Execution Steps

### Step 1: Find the Target
We run the program normally. It prints the address of the `secret_function`.

```powershell
.\vulnerable.exe test
```
*Output:* `Address of secret_function: 00007ff7167c1490`

### Step 2: Craft the Payload
We need to fill the distance between the **Buffer** and the **Return Address**.
*   **Buffer Size**: 64 bytes
*   **Saved Registers**: 8 bytes
*   **Total Offset**: 72 bytes

**Target Payload Structure:**
`[ 72 bytes of Junk "A" ] + [ Address of Secret Function ]`

### Step 3: Launch the Attack
We use a Python script `run_attack.py` to send this exact binary (raw bytes) to the program.

```powershell
python run_attack.py
```

**Result:**
The program crashes safely, but BEFORE functioning, it "returns" to our secret function.

> `SUCCESS: You have entered the secret function!`
