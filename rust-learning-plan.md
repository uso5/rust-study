# Rust Learning Plan - Hands-On Guide

## Prerequisites
- Basic programming knowledge (any language)
- Install Rust: https://rustup.rs/
- Code editor (VS Code with rust-analyzer extension recommended)

---

## Week 1-2: Rust Fundamentals

### Day 1-2: Getting Started
**Theory:**
- What is Rust and why use it?
- Cargo basics (build system and package manager)
- Basic syntax and Hello World

**Hands-On:**
```rust
// Exercise 1: Create your first program
// Create a new project: cargo new hello_rust
// Print "Hello, Rust!" and your name
```

**Practice:**
1. Create a program that asks for user input and prints a greeting
2. Use variables (mutable and immutable)
3. Basic data types: integers, floats, booleans, characters

### Day 3-4: Control Flow
**Theory:**
- if/else statements
- loops (loop, while, for)
- match expressions

**Hands-On:**
```rust
// Exercise 2: Number guessing game
// User guesses a random number between 1-100
// Provide feedback: too high, too low, or correct
```

**Practice:**
1. FizzBuzz program (1-100: print Fizz for 3s, Buzz for 5s, FizzBuzz for both)
2. Calculator with basic operations (+, -, *, /)
3. Temperature converter (Celsius to Fahrenheit and vice versa)

### Day 5-7: Functions and Ownership Basics
**Theory:**
- Function definitions and parameters
- Return values
- Introduction to ownership concept
- Stack vs Heap

**Hands-On:**
```rust
// Exercise 3: Function library
// Create functions for:
// - Calculate area of circle, rectangle, triangle
// - Find largest number in a list
// - Check if string is palindrome
```

**Practice:**
1. Write a function that reverses a string
2. Create a function that finds prime numbers up to N
3. Build a simple todo list (add, display items using Vec)

---

## Week 3-4: Ownership, Borrowing & References

### Day 8-10: Deep Dive into Ownership
**Theory:**
- Ownership rules
- Move semantics
- Clone and Copy traits
- References and borrowing
- Mutable vs immutable references

**Hands-On:**
```rust
// Exercise 4: String manipulation
// Create functions that:
// - Take ownership of a String and return it modified
// - Borrow a String and return its length
// - Accept mutable reference and modify in place
```

**Practice:**
1. Implement a function that counts word occurrences in text
2. Build a simple contact manager (add, search, remove contacts)
3. Create a banking system (accounts with deposits/withdrawals)

### Day 11-14: Slices and Structs
**Theory:**
- String slices and array slices
- Struct definitions
- Method syntax (impl blocks)
- Tuple structs and unit structs

**Hands-On:**
```rust
// Exercise 5: Student management system
// Create Student struct with name, age, grades
// Implement methods:
// - Calculate average grade
// - Display student info
// - Compare students by grade
```

**Practice:**
1. Build a Rectangle struct with area and perimeter methods
2. Create a Book library system (Book struct, methods to borrow/return)
3. Implement a simple Point and Shape system (geometric calculations)

---

## Week 5-6: Advanced Concepts

### Day 15-17: Enums and Pattern Matching
**Theory:**
- Enum definitions
- Option and Result enums
- Pattern matching with match
- if let and while let

**Hands-On:**
```rust
// Exercise 6: Traffic light simulator
// Create enum for TrafficLight (Red, Yellow, Green)
// Implement state transitions
// Add timer for each state
```

**Practice:**
1. Create a coin flipping simulator with enums
2. Build a simple state machine (vending machine)
3. Implement Option handling for safe division function

### Day 18-21: Error Handling
**Theory:**
- panic! and unrecoverable errors
- Result<T, E> type
- ? operator
- Custom error types

**Hands-On:**
```rust
// Exercise 7: File reader with error handling
// Read file, handle errors gracefully
// Parse content and validate data
// Return Result types
```

**Practice:**
1. Create a safe calculator that handles division by zero
2. Build a config file parser with validation
3. Implement a function that validates email addresses

---

## Week 7-8: Collections and Iterators

### Day 22-24: Common Collections
**Theory:**
- Vectors (Vec<T>)
- Strings and String slices
- HashMaps
- When to use each collection

**Hands-On:**
```rust
// Exercise 8: Text analyzer
// Read text, count:
// - Word frequency (HashMap)
// - Most common words
// - Average word length
```

**Practice:**
1. Implement a shopping cart with items and prices
2. Create a phone book with search functionality
3. Build a simple inventory management system

### Day 25-28: Iterators and Closures
**Theory:**
- Iterator trait
- Iterator adaptors (map, filter, fold)
- Closures and capture modes
- Functional programming patterns

**Hands-On:**
```rust
// Exercise 9: Data processing pipeline
// Given list of numbers:
// - Filter even numbers
// - Square them
// - Sum the results
// All using iterators and closures
```

**Practice:**
1. Implement custom iterator for Fibonacci sequence
2. Create a filter for processing log files
3. Build a data transformation pipeline

---

## Week 9-10: Real-World Projects

### Project 1: Command-Line Todo Application
**Features:**
- Add, list, complete, delete tasks
- Save/load from file
- Filter by status
- Use clap crate for CLI parsing

**Skills Practiced:**
- File I/O
- Error handling
- Structs and methods
- Collections
- External crates

### Project 2: Web Scraper
**Features:**
- Fetch web pages
- Parse HTML
- Extract specific data
- Save to JSON/CSV
- Use reqwest and scraper crates

**Skills Practiced:**
- Async programming basics
- External dependencies
- String manipulation
- Error handling

### Project 3: REST API Server
**Features:**
- Create simple REST API
- CRUD operations
- JSON serialization
- Use actix-web or rocket crate

**Skills Practiced:**
- Web frameworks
- Ownership in web context
- Async/await
- Testing

---

## Week 11-12: Advanced Topics

### Concurrency
**Theory:**
- Threads
- Message passing with channels
- Shared state with Mutex and Arc
- Fearless concurrency

**Hands-On:**
```rust
// Exercise 10: Parallel file processor
// Process multiple files concurrently
// Aggregate results
// Handle synchronization
```

### Lifetimes
**Theory:**
- Lifetime annotations
- Lifetime elision rules
- Generic lifetimes in structs

**Hands-On:**
```rust
// Exercise 11: Reference holder
// Create struct that holds references
// Implement methods with proper lifetimes
```

### Traits and Generics
**Theory:**
- Trait definitions and implementations
- Generic functions and structs
- Trait bounds
- Associated types

**Hands-On:**
```rust
// Exercise 12: Generic container
// Create generic Stack<T>
// Implement Display trait
// Add trait bounds
```

---

## Ongoing Practice Projects

### Beginner Level
1. Password generator
2. Markdown to HTML converter
3. CSV parser
4. Unit converter
5. Expense tracker CLI

### Intermediate Level
1. Chat application (TCP/UDP)
2. Database wrapper library
3. Image processor
4. Static site generator
5. Package manager client

### Advanced Level
1. Build your own HTTP server
2. Create a simple database
3. Game engine (e.g., chess)
4. Compiler for simple language
5. Blockchain implementation

---

## Essential Resources

### Official Documentation
- The Rust Book: https://doc.rust-lang.org/book/
- Rust by Example: https://doc.rust-lang.org/rust-by-example/
- Rustlings (exercises): https://github.com/rust-lang/rustlings

### Practice Platforms
- Exercism Rust Track: https://exercism.org/tracks/rust
- Codewars Rust Kata: https://www.codewars.com/
- LeetCode (has Rust support)

### Community
- r/rust subreddit
- Rust Users Forum: https://users.rust-lang.org/
- Discord: Rust Programming Language Community

### YouTube Channels
- Jon Gjengset
- Let's Get Rusty
- No Boilerplate

---

## Weekly Checklist

Each week, ensure you:
- [ ] Read theory for 30-60 minutes
- [ ] Code hands-on exercises (1-2 hours daily)
- [ ] Build one small project
- [ ] Review and refactor previous code
- [ ] Ask questions in community forums
- [ ] Read other people's Rust code on GitHub

---

## Tips for Success

1. **Write code daily** - Even 30 minutes helps build muscle memory
2. **Embrace the compiler** - Error messages teach you Rust
3. **Read error messages carefully** - They're usually very helpful
4. **Don't fight the borrow checker** - Learn to work with it
5. **Start small** - Master basics before moving to advanced topics
6. **Join the community** - Ask questions, help others
7. **Read real Rust code** - Study popular crates on crates.io
8. **Practice ownership** - It's the hardest but most important concept
9. **Use clippy** - Run `cargo clippy` for code improvements
10. **Write tests** - Practice with `#[test]` annotations

---

## Milestones

- **Week 2:** Build simple CLI tool independently
- **Week 4:** Understand ownership without compiler errors
- **Week 6:** Handle errors properly with Result types
- **Week 8:** Use iterators and functional patterns naturally
- **Week 10:** Complete first real-world project
- **Week 12:** Understand lifetimes and write concurrent code

---

## Next Steps After 12 Weeks

1. Contribute to open-source Rust projects
2. Build a portfolio project
3. Explore specific domains:
   - Web development (actix-web, rocket, axum)
   - Systems programming
   - WebAssembly
   - Embedded systems
   - Game development (bevy)
4. Consider certification or professional projects
5. Mentor others learning Rust

Remember: Rust has a steep learning curve, but the benefits are worth it. Be patient with yourself, and celebrate small wins!
