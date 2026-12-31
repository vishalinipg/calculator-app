<div align="center">

# Calculator App

A clean, iPhone-inspired desktop calculator built with Java Swing and AWT.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Java_Swing-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![AWT](https://img.shields.io/badge/Java_AWT-4E8EA2?style=for-the-badge&logo=openjdk&logoColor=white)

</div>

---

## Overview

**Calculator App** is a lightweight desktop GUI application with zero external dependencies. It mimics the classic iPhone calculator layout—dark display, light-gray utility keys, dark-gray digits, and orange operator buttons—and handles everyday arithmetic with instant feedback.

## Features

- **Core Arithmetic** — Addition (`+`), subtraction (`-`), multiplication (`×`), and division (`÷`)
- **Utility Controls** — All Clear (`AC`), sign toggle (`+/-`), and percentage (`%`)
- **Decimal Support** — Accurate floating-point input with duplicate-dot prevention
- **Clean Formatting** — Whole-number results automatically strip trailing `.0` (e.g., `42 × 8 = 336`)
- **Zero Dependencies** — Runs anywhere with a standard JDK installed

## Screenshots

| Initial View | Calculation (`42 × 8 = 336`) |
| :---: | :---: |
| ![Calculator initial view](screenshots/calculator-home.png) | ![Calculator result view](screenshots/calculator-result.png) |

## Architecture

```mermaid
flowchart LR
    A["App.java (Entry Point)"] --> B["Calculator (JFrame)"]
    B --> C["Display Panel (JLabel)"]
    B --> D["Buttons Panel (5×4 GridLayout)"]
    D -->|ActionEvent| E["ActionListener"]
    E -->|Updates A, operator, B| F["Calculation Engine"]
    F -->|removeZeroDecimal| C
```

1. **`App.java`** boots the application by instantiating `Calculator`.
2. **`Calculator.java`** constructs the `360×540` window using a `BorderLayout` (`NORTH`: display, `CENTER`: 5×4 button grid).
3. Every button click triggers a single `ActionListener` that updates internal state (`A`, `operator`, `B`), computes the result, formats it via `removeZeroDecimal()`, and renders it to the display.

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| Language | Java | Core application logic and state management |
| UI Framework | Java Swing | `JFrame`, `JPanel`, `JLabel`, `JButton`, and borders |
| Layout & Events | Java AWT | `BorderLayout`, `GridLayout`, colors, fonts, and `ActionListener` |

## Project Structure

```text
calculator-app/
├── src/
│   ├── App.java              # Application entry point
│   └── Calculator.java       # GUI layout, event handling, and arithmetic logic
├── screenshots/
│   ├── calculator-home.png   # Default launch screen
│   └── calculator-result.png # Sample calculation result
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- **JDK** installed (`java` and `javac` available in your `PATH`)

### Clone, Compile & Run

```bash
git clone https://github.com/vishalinipg/calculator-app.git
cd calculator-app

javac -encoding UTF-8 -d bin src/App.java src/Calculator.java
java -cp bin App
```

> **Tip:** `-encoding UTF-8` ensures operator symbols (`÷`, `×`, `√`) compile consistently across all operating systems.

## Known Limitations & Roadmap

- The `√` (square root) button is displayed in the keypad grid but its click handler is not yet implemented.
- Planned enhancements: wire up `√` calculation, keyboard input support, division-by-zero error display, and chained operations.

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
