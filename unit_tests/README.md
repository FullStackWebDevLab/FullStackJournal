# Unit Tests

A unit test checks one small piece (unit) of your code to confirm it behaves correctly under different conditions.

Example:

```js
function add(a, b) {
  return a + b;
}
```

Possible tests:

* `add(2, 3)` should return `5`.
* `add(-1, 1)` should return `0`.
* `add(0, 0)` should return `0`.

A unit test should focus on one function without depending on databases, web servers, or external APIs.

**Benefits**:
  * Detect bugs early.
  * Make refactoring safer.
  * Document expected behavior.
  * Increase confidence before deployment.

---

**Popular testing frameworks**:
  * **Jest** (most popular)
  * **Mocha**
  * **Vitest**
  * **Node.js built-in test runner** (`node:test`)

This tutorial will use **Jest**

## Jest Setup

Installation:

```bash
npm install --save-dev jest
```

Update `package.json`:

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

Run tests:

```bash
npm test
```

---

## Basic project structure

```
project/
│
├── src/
│   └── math.js
│
├── tests/
│   └── math.test.js
│
├── package.json
└── node_modules/
```

---

# Your first function

`src/math.js`

```js
function add(a, b) {
  return a + b;
}

module.exports = { add };
```

---

# Your first test

`tests/math.test.js`

```js
const { add } = require("../src/math");

test("adds two numbers", () => {
  expect(add(2, 3)).toBe(5);
});
```

Run:

```bash
npm test
```

Output:

```
PASS tests/math.test.js
✓ adds two numbers
```

---

# Anatomy of a test

```js
test("adds two numbers", () => {
  expect(add(2, 3)).toBe(5);
});
```

Parts:

* `test()` defines a test.
* `"adds two numbers"` describes the test.
* `expect()` checks a value.
* `toBe()` compares values.

---
# Common matchers

### Equality

```js
expect(5).toBe(5);
```

### Objects

```js
expect({ a: 1 }).toEqual({ a: 1 });
```

### Boolean

```js
expect(isAdmin).toBe(true);
```

### Null

```js
expect(value).toBeNull();
```

### Undefined

```js
expect(value).toBeUndefined();
```

### Arrays

```js
expect(users).toContain("Alice");
```

### Strings

```js
expect(message).toMatch(/hello/i);
```

---

# Arrange, Act, Assert (AAA)

Most tests follow this pattern.

```js
test("subtracts numbers", () => {
  // Arrange
  const a = 10;
  const b = 3;

  // Act
  const result = subtract(a, b);

  // Assert
  expect(result).toBe(7);
});
```

---

# Testing exceptions

Function:

```js
function divide(a, b) {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }

  return a / b;
}
```

Test:

```js
expect(() => divide(5, 0)).toThrow();
```

Or:

```js
expect(() => divide(5, 0))
  .toThrow("Cannot divide by zero");
```

---

# Testing asynchronous code

Function:

```js
async function fetchUser() {
  return { id: 1 };
}
```

Test:

```js
test("returns a user", async () => {
  const user = await fetchUser();

  expect(user.id).toBe(1);
});
```

---

# Grouping tests

```js
describe("Math functions", () => {

  test("adds numbers", () => {
    expect(add(1, 2)).toBe(3);
  });

  test("subtracts numbers", () => {
    expect(subtract(5, 2)).toBe(3);
  });

});
```

`describe()` groups related tests.

---

# Setup and cleanup

Before each test:

```js
beforeEach(() => {
  console.log("Starting test");
});
```

After each test:

```js
afterEach(() => {
  console.log("Finished test");
});
```

Useful for resetting data.

---

# Mocking

Sometimes a function depends on something external.

Example:

```js
function getWeather(api) {
  return api.fetchWeather();
}
```

Instead of calling a real API:

```js
const fakeApi = {
  fetchWeather: () => "Sunny"
};

expect(getWeather(fakeApi)).toBe("Sunny");
```

This is called **mocking**.

Jest also provides:

```js
const fn = jest.fn();
```

Example:

```js
const sendEmail = jest.fn();

sendEmail("hello");

expect(sendEmail).toHaveBeenCalled();
expect(sendEmail).toHaveBeenCalledTimes(1);
```

---

# Good test names

Poor:

```js
test("test1")
```

Better:

```js
test("returns false when password is incorrect")
```

The test name should explain the expected behavior.

---

# What to test

Focus on:

* Normal inputs
* Edge cases
* Invalid inputs
* Error conditions
* Empty values
* Boundary values

Example:

```js
sum([], [])
sum([1], [])
sum([], [2])
sum(null)
sum(undefined)
```

---

# What not to unit test

Do not use unit tests for:

* Real databases
* Real network requests
* Real file systems
* External APIs

Use **integration tests** for those.

---

# Common mistakes

### Testing multiple things at once

Bad:

```js
test("everything works", () => {
    ...
});
```

Better:

```js
test("adds numbers")
test("subtracts numbers")
test("multiplies numbers")
```

---

### Sharing state

Avoid:

```js
let count = 0;
```

One test should not affect another.

---

### Writing huge tests

A good unit test is usually short and focused.

---

# Example: Complete test file

```js
const { add } = require("../src/math");

describe("add()", () => {

  test("adds positive numbers", () => {
    expect(add(2, 3)).toBe(5);
  });

  test("adds negative numbers", () => {
    expect(add(-2, -3)).toBe(-5);
  });

  test("adds zero", () => {
    expect(add(5, 0)).toBe(5);
  });

});
```

---

# Best practices

* Test one behavior per test.
* Give tests clear names.
* Keep tests independent.
* Test both success and failure cases.
* Prefer simple, readable tests over clever ones.
* Run tests frequently during development.

---

# Quick Reference

| Concept          | Example                         |
| ---------------- | ------------------------------- |
| Create a test    | `test("description", () => {})` |
| Group tests      | `describe("group", () => {})`   |
| Compare values   | `expect(value).toBe(x)`         |
| Compare objects  | `expect(obj).toEqual(obj2)`     |
| Check arrays     | `expect(arr).toContain(item)`   |
| Check exceptions | `expect(fn).toThrow()`          |
| Async test       | `await` inside an `async` test  |
| Mock function    | `jest.fn()`                     |
| Run tests        | `npm test`                      |

## Learning roadmap

1. Learn how to write simple unit tests with Jest.
2. Learn matchers (`toBe`, `toEqual`, `toContain`, `toThrow`, etc.).
3. Learn to test asynchronous code.
4. Learn mocking (`jest.fn()` and module mocks).
5. Learn code coverage and aim to cover important business logic, rather than chasing 100% coverage.
6. Learn integration and end-to-end testing, and understand when each type is appropriate.

