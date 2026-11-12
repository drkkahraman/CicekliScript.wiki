# 🌸 CicekliScript Wiki

[![Release](https://img.shields.io/badge/Release-v1.2.0-blue.svg)](https://github.com/drkkahraman/CicekliScript)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![VS Code Extension](https://img.shields.io/badge/VS_Code-Marketplace-indigo.svg)](https://marketplace.visualstudio.com/items?itemName=dorukkdev.cicekliscript)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20macOS-lightgrey.svg)]()

> **Python Simplicity + C Performance + Mandatory Semicolon (`;`)**  
> CicekliScript (`ccl`) is a modern, dynamic, hardware-accelerated programming language built from scratch in pure C11. It features native double-buffered 2D GUI windows, an NVIDIA CUDA tensor compute engine, and an interactive step debugger.

---

## 📑 Wiki Table of Contents

- 🚀 **[Quick Start & Installation](Installation-Guide)** — Setup instructions for Linux, Windows (WSL 2 / WSLg), and macOS.
- 🎨 **[VS Code Extension](VS-Code-Extension)** — Zero-setup extension, bundled compilers, and developer tooling.
- 📖 **[Language & Syntax Guide](Language-Guide)** — Variables, types, mandatory `;` rules, conditionals, and loops.
- 🧩 **[Functions & Closures](Functions)** — `def`, anonymous functions, recursion, and lexical scoping.
- 📚 **[Standard Library Reference](API-Reference)** — Complete reference for `cicekli.*`, `math.*`, `doc.*`, and `file.*`.
- 🖼️ **[2D Graphical User Interface (GUI)](GUI-Guide)** — Hardware-accelerated Cairo & X11 / Win32 GDI windows.
- ⚡ **[CUDA & GPU Tensor Engine](GPU-Tensor-Guide)** — Native NVIDIA CUDA tensor operations and matrix multiplication.
- 🐞 **[Interactive CLI Debugger & DAP](Debugging)** — Step-by-step CLI debugging commands and VS Code DAP integration.
- 💡 **[Example Projects](Examples)** — Interactive chatbots, calculators, 2D animations, and log analysis scripts.

---

## ⚡ Quick Start in 1 Minute

### 1. Build and Install (Linux / WSL)
```bash
# Install required build tools and graphics libraries
sudo apt update && sudo apt install -y build-essential libcairo2-dev libx11-dev git

# Clone repository and build
git clone https://github.com/drkkahraman/CicekliScript.git
cd CicekliScript
make && sudo make install
```

### 2. Write and Run Your First Script (`hello.ccl`)
```javascript
// In CicekliScript, every statement and block terminator ends with ';'
cicekli.println("🌸 Welcome to CicekliScript!");

name = cicekli.input("Enter your name: ");
cicekli.println("Have a great coding session,", name + "!");
```

```bash
ccl hello.ccl
```

### 3. Execution Modes
- **Interactive REPL Shell:** `ccl` *(Type `exit();` or `quit;` to leave)*
- **One-Liner Execution:** `ccl -c 'cicekli.println("Square root of 144 is", math.sqrt(144));'`
- **Interactive CLI Debugger:** `ccl --debug program.ccl` or `ccl -d program.ccl`

---

## 🌟 Core Language Highlights

### 1. Variables & Dynamic Typing
```javascript
name = "Traveler";     # string
age = 24;              # number
ratio = 3.14;          # number (float)
isActive = true;       # bool
nothing = null;        # null / None
```

### 2. Conditional Blocks (`if`, `elif`, `else`)
```javascript
score = 85;

if (score >= 90) {
    cicekli.println("Grade: A (Excellent)");
} elif (score >= 80) {
    cicekli.println("Grade: B (Good)");
} else {
    cicekli.println("Retake required.");
}; # <-- Semicolon ';' is mandatory after closing brace!
```

### 3. Flexible Loops
```javascript
// Python-style for..in
fruits = ["Apple", "Banana", "Cherry"];
for (f in fruits) {
    cicekli.println("Fruit:", f);
};

// Numeric ranges (range)
for (i in range(1, 6)) {
    cicekli.print(i, " ");
};

// C-style counter loop
for (i = 0; i < 5; i = i + 1) {
    cicekli.println("Counter:", i);
};
```

### 4. Functions & Closures
```javascript
// Standard named function
def add(a, b) {
    return a + b;
};

// Anonymous function / First-class citizen
square = cicekli.deffunction(x) {
    return x * x;
};

cicekli.println("Sum   :", add(15, 25));
cicekli.println("Square:", square(7));
```

### 5. Dynamic Lists & Negative Indexing
```javascript
numbers = [10, 20, 30, 40, 50];

cicekli.println("First element:", numbers[0]);   // 10
cicekli.println("Last element :", numbers[-1]);  // 50 (Python-style negative indexing)

numbers.append(60);
numbers.sort();
numbers.reverse();
```

---

## 🚀 Key Modules & Capabilities

### 📄 Document & File I/O (`doc.*`)
Write multi-variable reports and formatted outputs in a single line with `\n` support:
```javascript
filename = "report.txt";
doc.write(filename, "=== SYSTEM REPORT ===\n", "User: ", "Doruk", "\nScore: ", 98.5, "\n");
doc.add(filename, "Status: Success\n");

content = doc.read(filename);
cicekli.println(content);
```

### 🖼️ Hardware-Accelerated 2D GUI (`cicekli.window`)
Render double-buffered vector graphics powered by Cairo and X11 / Win32 GDI without external heavy frameworks:
```javascript
win = cicekli.window(400, 300, "CicekliScript GUI");
win.color("#1e1e2e");
win.text("CicekliScript 2D", "#89b4fa", 20, 100, 40);
win.circle(200, 150, 45, "#f38ba8");
win.mainloop();
```

### ⚡ NVIDIA CUDA GPU Tensor Engine
```javascript
if (cicekli.cuda.is_available()) {
    cicekli.println("Active GPU:", cicekli.cuda.device_name());
    
    A = cicekli.tensor([[1.0, 2.0], [3.0, 4.0]], "cuda");
    B = cicekli.tensor([[5.0, 6.0], [7.0, 8.0]], "cuda");
    
    // Hardware-accelerated matrix multiplication (GEMM)
    C = A.matmul(B);
    C.print();
};
```

---

## 🛠️ VS Code Extension (Zero-Setup)

The official CicekliScript extension is published on the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=dorukkdev.cicekliscript):

```bash
ext install dorukkdev.cicekliscript
```

- **Bundled Compilers:** Pre-compiled 64-bit Linux (`ccl`) and Windows (`ccl.exe`) binaries ship inside the extension package for instant coding without manual toolchain setups.
- **Native Debugging:** Full Debug Adapter Protocol (DAP) integration—press <kbd>F5</kbd> for gutter breakpoints, watch expressions, local variable inspection, and call stacks.
- **Live Canvas Preview:** Preview desktop GUI windows side-by-side in VS Code as an HTML5 Canvas Webview panel.

---

## 🤝 Contributing & Community

Bug reports, feature suggestions, and contributions are always welcome!
- 🐛 **Issue Tracker:** [GitHub Issues](https://github.com/drkkahraman/CicekliScript/issues)
- ⭐ **Star the Project:** If you enjoy CicekliScript, consider starring the repository!

*Licensed under the MIT License. © 2026 Doruk Kahraman & CicekliScript Contributors.*