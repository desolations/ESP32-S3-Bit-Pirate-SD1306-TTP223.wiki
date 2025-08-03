
# How to Contribute

Contributing to this firmware is **simple**. As a contributor, you only need to focus on the Controller and Service related to the protocol where you want to add a new command, no need to worry about the rest of the system.

---

## Basic Steps

### 1. Create a `handleXXX` Method in the Appropriate Controller

Each terminal command is handled in a *Controller* (e.g., `UartController`, `I2cController`, `LedController`, etc.).

Example:
```cpp
void UartController::handleRead() {
    terminalView.println("UART Read: Streaming until [ENTER] is pressed...");
    uartService.flush();

    while (true) {
        // Stop if ENTER is pressed
        char key = terminalInput.readChar(); // read a char, non blocking
        if (key == '\r' || key == '\n') {
            terminalView.println("\nUART Read: Stopped by user.");
            break;
        }

        // Print UART data as it comes
        while (uartService.available() > 0) {
            char c = uartService.read();
            terminalView.print(std::string(1, c)); // print to the terminal
        }
    }
}
```

---

### 2. Use `terminalView` and `terminalInput` for I/O

- `terminalView` handles output (print, println).
- `terminalInput` handles input (readChar for keypresses, etc.).

---

### 3. Use Helpers to validate and parse Arguments

For commands with arguments, you can use:

- `ArgTransformer` to convert strings into `uint8_t`, `uint32_t`, hex, etc.
- `UserInputManager` for interactive prompts and validation (yes/no, pin number, validated strings, hex list, etc.).

---

### 4. Delegate Low-Level Logic to Services

The **Controller** is for high-level logic and user interaction.
The **Service** handles protocol-level actions.

Example:
```cpp
char UartService::read() {
    return Serial1.read();
}

void UartService::write(char c) {
    Serial1.write(c);
}

```

---

### 📎 Summary

| Component         | Responsibility                  |
|------------------|----------------------------------|
| Controller        | High-level logic, terminal I/O  |
| Service           | Low-level protocol logic        |
| terminalView      | Output to terminal (web and serial)             |
| terminalInput     | Input from user (web and serial)               |
| ArgTransformer    | String arguments to typed value            |
| UserInputManager  | Ask for a certain input type and validate it  |
