Welcome to the Calculadora-Cientifica wiki!

This implementation uses the V0 tool

Here is the prompt used:
Thought for 6 seconds```typescriptreact project="calculator"
...
```

I've created a fully functional scientific calculator in React using Tailwind CSS. Here's what it includes:

## Features

- Display area showing both the input expression and calculated result
- Basic operations: 0-9, +, -, *, /, =, C (clear), DEL (delete)
- Scientific operations: sin, cos, tan, log, ln, sqrt, x², x^y, π, e, (, )
- Toggle button to switch between basic and scientific modes
- Keyboard input support
- Expression evaluation using mathjs


## Implementation Details

- Uses React hooks (useState) to manage the calculator state
- Responsive grid layout with Tailwind CSS styling
- Soft shadows, rounded corners, and hover effects for buttons
- Error handling for invalid expressions
- Support for nested operations and parentheses


The calculator has a clean, modern interface with color-coded buttons for different operations. The scientific mode can be toggled on and off, and the calculator supports both mouse clicks and keyboard input.

To use the calculator, simply:

1. Click the buttons or use your keyboard to input expressions
2. Press "=" or Enter to calculate the result
3. Use "C" to clear everything or "DEL" to remove the last character
4. Toggle between basic and scientific modes as needed
