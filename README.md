<h1 align="center">☕ Java Visualizer</h1>

<p align="center">
  <b>See what your Java code is really doing, one line at a time.</b><br/>
  Step through small programs and watch the <b>stack</b>, the <b>heap</b> and every reference between them.
</p>

<p align="center">
  <a href="https://suvad-x.github.io/java_visualizer/java.html"><img src="https://img.shields.io/badge/▶%20Try%20it%20live-0f766e?style=for-the-badge" /></a>
  <img src="https://img.shields.io/badge/HTML-e34f26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-f7df1e?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/No%20install-1e293b?style=for-the-badge" />
</p>

<p align="center">
  <img src="screenshots/demo.webp" width="85%" alt="Stepping through a Java program in the visualizer" />
</p>

---

## 🤔 Why I built it

Output questions in Java exams are tricky. *"If `s2 = s1` and I change `s2`, what happens to `s1`?"*
Reading the code, it's easy to guess wrong. Seeing it, it clicks instantly.
This tool draws the memory for you, so you **see** that two references can point to the same object.

## 🚀 How to use it

**1. Write or pick some code**

Choose one of the ready-made examples, or paste your own Java program into the editor.

<p align="center"><img src="screenshots/editor.png" width="75%" alt="The code editor" /></p>

**2. Click Visualize**, then move through the program:

| Control | What it does |
|---|---|
| **Next** / **Back** | Run one line forward or backward |
| **Slider** | Jump to any step |
| **→** / **←** keys | Same as Next / Back on your keyboard |
| **Edit code** | Go back and change the program |

**3. Watch the memory change**

The highlighted line is the one about to run. Variables appear in the **Stack**, objects appear in the **Heap**, and the arrows show which reference points where. Anything your program prints shows up under **Output**.

<p align="center"><img src="screenshots/stepping.png" width="75%" alt="Stack, heap and arrows while stepping" /></p>

## 📚 Built-in examples

`Two references, one object` · `Array and for loop` · `Pass by value` · `Inheritance and super` · `ArrayList and printf` · `Exceptions`

## ✅ What it understands

**Supported:** `int` `double` `boolean` `char` `String` · arrays and 2D arrays · `if` `for` `while` `do-while` for-each `switch` · classes, constructors, methods, `static`, `this` · `extends`, `super`, overriding, abstract classes, `toString()` · `ArrayList`, `printf` · `try` / `catch` / `finally`, `throw` and custom exceptions

**Not yet:** interfaces, `Scanner`, `HashMap`, files. Strings are shown as plain values, and programs can run up to 600 steps.

## 💻 Run it yourself

No install, no server. It's one file.

```bash
git clone https://github.com/suvad-x/java_visualizer.git
```

Then open **`java.html`** in any browser. That's it.

---

<p align="center">
  Made with ☕ by <a href="https://github.com/suvad-x"><b>Suvaid Dawar</b></a> · Cyber Security @ UET Lahore<br/>
  <sub>© 2026 Suvaid Dawar. All rights reserved.</sub>
</p>
