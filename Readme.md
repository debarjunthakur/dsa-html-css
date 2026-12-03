# LeetCode in HTML and CSS

LeetCode problems solved with only HTML and CSS. There is no JavaScript.

## Problems

| # | Problem | Page |
|---|---------|------|
| 1 | Two Sum | `LeetCode1.html` |
| 2 | Add Two Numbers | `LeetCode2.html` |
| 3 | Longest Substring Without Repeating Characters | `LeetCode3.html` |

`index.html` links to all three.

## Run it

Open `index.html` in a browser. No build step or server is needed.
It needs a browser from 2024 or later (Chrome, Edge, Safari or Firefox), because it uses `@property` and `color-mix()`.

Each page has two tabs:

- **Solution**: the problem, the algorithm, and a live machine. Change the input, press Run, and step through the trace.
- **Code**: how the CSS works, written for beginners.

## How it works

- Radio buttons hold the input.
- `@property` integers hold the variables, and `calc()`, `min()`, `max()` and `clamp()` do the maths.
- The loop is unrolled into a fixed number of steps, because CSS cannot loop.
- A CSS animation counts a clock variable, and a multiplexer shows the step the clock is on.

## Limits

The inputs are small and fixed (for example, 8 numbers in Two Sum), because every extra input needs more radios and more steps in the CSS.
