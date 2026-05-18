# C++ Coding Instructions for GitHub Copilot

## General Principles
- Use **modern C++ (C++17 or later)** features wherever appropriate.
- Prefer **readability, maintainability, and safety** over clever or overly complex code.
- Follow **RAII (Resource Acquisition Is Initialization)** principles.
- Avoid undefined behavior and ensure memory safety.

---

## Coding Style
- Use consistent naming conventions:
  - Classes: `PascalCase`
  - Functions: `camelCase`
  - Variables: `snake_case`
  - Constants: `UPPER_CASE`
- Keep functions **small and focused** (single responsibility).
- Add meaningful comments only where necessary (avoid obvious comments).

---

## Memory Management
- Prefer **smart pointers** over raw pointers:
  - `std::unique_ptr` for ownership
  - `std::shared_ptr` only when shared ownership is required
- Avoid manual `new` and `delete`
- Use stack allocation whenever possible

---

## Modern C++ Features
Encourage use of:
- `auto` for type inference (when it improves clarity)
- Range-based for loops
- `constexpr` where possible
- `std::optional`, `std::variant`, `std::any` where appropriate
- Structured bindings
- Lambda expressions

Avoid:
- Old C-style casts → use `static_cast`, `reinterpret_cast`, etc.
- Raw arrays → prefer `std::vector`, `std::array`

---

## Error Handling
- Prefer **exceptions** for error handling unless performance-critical
- Use `std::optional` or `std::expected` (if available) for recoverable errors
- Validate inputs early

---

## Performance Guidelines
- Avoid unnecessary copies → use references (`const&`)
- Use move semantics (`std::move`) where appropriate
- Prefer `emplace_back` over `push_back` when constructing objects
- Minimize dynamic memory allocations

---

## Concurrency
- Use C++ standard threading library (`<thread>`, `<mutex>`, `<future>`)
- Avoid data races; use proper synchronization primitives
- Prefer high-level abstractions over manual thread management

---

## STL Usage
- Prefer STL containers and algorithms over custom implementations
- Use algorithms like:
  - `std::transform`
  - `std::find`
  - `std::sort`
- Avoid reinventing standard utilities

---

## Header and Source File Practices
- Use `.hpp` or `.h` for headers, `.cpp` for implementation
- Include guards or `#pragma once`
- Minimize header dependencies (use forward declarations)

---

## Logging and Debugging
- Use a consistent logging approach (e.g., spdlog or similar)
- Avoid `std::cout` in production code
- Use assertions (`assert`) for invariant checks

---

## Testing
- Write code that is **testable**
- Prefer dependency injection over hardcoding dependencies
- Use unit testing frameworks like:
  - Google Test
  - Catch2

---

## Security Best Practices
- Validate all external inputs
- Avoid buffer overflows (use safe containers)
- Be cautious with pointer arithmetic
- Avoid exposing sensitive data

---

## Documentation
- Use Doxygen-style comments for public APIs:

```cpp
/**
 * @brief Calculates the sum of two integers.
 * @param a First integer
 * @param b Second integer
 * @return Sum of a and b
 */
int add(int a, int b);
