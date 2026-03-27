# 💻 ProgrammerCalculator (Java Swing)

**Author:** İsmail Mert Uysal  
**Role:** Software Engineering Intern  
**Location:** Antalya, Türkiye  
**Contact:** [imertt1903@gmail.com](mailto:imertt1903@gmail.com)

---

## 📖 Overview

**ProgrammerCalculator** is a robust, Java-based graphical calculator designed specifically for software developers and computer science students. Built with **Java Swing**, it bridges the gap between standard arithmetic and low-level bitwise operations, offering a seamless experience across multiple number systems.

The application is engineered with **Event-Driven Programming** principles, ensuring a dynamic and responsive user interface that adapts to the user's selected mathematical base.

### ✨ Key Features

* **Multi-Base Logic Support:**
    * **Hexadecimal (HEX):** Full support for 0-9 and A-F.
    * **Decimal (DEC):** Standard base-10 arithmetic operations.
    * **Binary (BIN):** Restricted to 0 and 1, perfect for bit-level debugging.
* **Bitwise & Logical Operations:**
    * **Standard:** Addition (`+`), Subtraction (`-`), Multiplication (`*`), Division (`/`)
    * **Logic:** `AND`, `OR`, `XOR`, `NOT`
    * **Bit Shifting:** Left Shift (`<<`) and Right Shift (`>>`)
* **Intelligent UI Constraints:**
    * **Dynamic Button States:** The calculator automatically enables or disables buttons based on the active mode (e.g., A-F are disabled in Decimal mode, and 2-9 are disabled in Binary mode).
    * **Non-Editable Display:** Result field is protected to maintain calculation integrity.
* **One-Click Reset:** A dedicated "Clear" button to quickly reset the internal buffer and display.

---

## 🛠 Technical Stack

* **Language:** Java (JDK 8+)
* **GUI Framework:** Java Swing (AWT/Swing)
* **Concepts:** Bitwise manipulation, Number system conversions, GUI Layout Management.

---

## 🚀 Installation & Execution

### 1. Prerequisites
Ensure you have the Java Development Kit (JDK) installed on your system.

### 2. Run the Application
Open your terminal or command prompt and execute the following commands:

```bash
# Compile the source code
javac ProgrammerCalculator.java

# Run the application
java ProgrammerCalculator

🎮 Interface Guide
Select Base: Use the radio buttons to switch between HEX, DEC, or BIN.

Input: The keypad will highlight available digits for your current mode.

Calculate: Use logical operators like XOR or << to see immediate results in your selected base.

Clear: Hit the "Clear" button to start a new calculation.

📈 Roadmap
[ ] Floating Point Support: Add IEEE 754 representation for Binary mode.

[ ] History Sidebar: Log previous operations for quick reference.

[ ] Dark Mode: A modern UI theme for developer-friendly aesthetics.

[ ] Keyboard Shortcuts: Full support for physical keyboard input.