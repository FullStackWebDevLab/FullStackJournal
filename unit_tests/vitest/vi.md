# `vi`

This file should contain all information on `vi` API.

## `vi.mock`

`vi.mock` substitutes all imported modules from provided `path` with another module. Essentially mocking a module.

`vi.mock` is hoisted, which means it doesn't matter where you call it. It will always be executed before all imports.

**Note:** `vi.mock` works only for modules that were imported with the `import` keyword. It doesn't work with `require`.
