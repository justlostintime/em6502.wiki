[![github.com/justlostintim...](https://images.openai.com/thumbnails/url/45644Xicu1mUUVJSUGylr5-al1xUWVCSmqJbkpRnoJdeXJJYkpmsl5yfq5-Zm5ieWmxfaAuUsXL0S7F0Tw52zQyucI4PKyzPKUnV9XRKDE-uDDOIyvX38fXNKow0CCkzDy5xqjDzSCpKjvfIdPUJCy50NjRNLApXKwYA2dEpdw)](https://github.com/justlostintime/em6502)

The `em6502` project by [GitHub](https://github.com/justlostintime/em6502) user `justlostintime` is a comprehensive 6502/65C02 emulator and development environment designed for Linux systems. Developed using Gambas3, it provides a graphical user interface (GUI) and a command-line interface (CLI) for programming and debugging 6502-based applications.([[GitHub](https://github.com/justlostintime/em6502)])

### Key Features

* **6502/65C02 Emulation**: Accurately simulates the 6502 and 65C02 microprocessors, supporting both assembly and C programming.

* **Integrated Development Environment**: Offers a full development suite, including a built-in assembler, debugger, and support for the cc65 C compiler.([[GitHub](https://github.com/justlostintime/em6502)])

* **System Monitor and BASIC Interpreter**: Includes Corsham Technologies' CTMON65 monitor and a modified version of Bob Applegate's Tiny BASIC, both open-sourced and extended for enhanced functionality.([[GitHub](https://github.com/justlostintime/em6502)][1])

* **Profiling and Debugging Tools**: Features instruction-level profiling, memory monitoring, and symbolic debugging to aid in development.([[GitHub](https://github.com/justlostintime/em6502)])

* **Cross-Platform Support**: Available for various Linux distributions, with installation instructions provided for systems like Ubuntu, Debian, and openSUSE.

* **Command-Line Interface**: Supports running configurations directly from the terminal, facilitating automation and scripting.

* **Performance Enhancements**: Optimized for performance, though emulation speed may vary depending on the host system's capabilities.

### Installation

To install `em6502` on Debian-based systems, you can use the following commands:

```bash
sudo -i
curl -s --compressed "https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/KEY.gpg" | gpg --dearmor > /etc/apt/trusted.gpg.d/westwood-archive-key.gpg
sudo curl -s --compressed -o /etc/apt/sources.list.d/gsh.list "https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/gsh.list"
sudo apt update
sudo apt install em6502
```



For other distributions like openSUSE or Arch Linux, refer to the project's README for specific installation instructions.

For more information and to access the source code, visit the project's GitHub repository: [[justlostintime/em6502](https://github.com/justlostintime/em6502)](https://github.com/justlostintime/em6502).
