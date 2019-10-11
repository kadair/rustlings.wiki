# Rust Variables

Rust variables are **immutable** by default.

The following won't compile:
```
fn main() {
    let mut x = 5;
    println!("The value of x is: {}", x);
    x = 6;
    println!("The value of x is: {}", x);
}
```

Rust encourages immutability:
* If one part of the program assumes a value will never change and another part of the code attempts to change that value, this causes a bug that could be difficult to uncover. The Rust compiler thus guarantees that a value intended to be immutable will not change.
* With smaller data structures, a functional programming style brings clarity to the problem, even if there is a performance penalty.

You can still make variables **mutable**, using the `mut` keyword. This may be valuable when using large data structures, since mutating an instance in place can be faster than copying and returning newly allocated instances.

```
fn main() {
    let mut x = 5;
    println!("The value of x is: {}", x);
    x = 6;
    println!("The value of x is: {}", x);
}
```

Since you can use `mut` with an immutable variable, it's not a constant. 

**Constants**
* can never be mutable;
* are declared using `const` instead of `let`;
* must have a type annotation;
* can be declared in any scope (including global);
* can only be set to a constant expression (not the result of a function call or any other value that is only computed at runtime);
* are valid for the entire time a program runs, within the scope they were declared in.

```
const MAX_POINTS: u32 = 100_000;
```

**Shadowing** occurs in Rust when a new variable is declared with the same name as a previous variable:
```
fn main() {
    let x = 5;

    let x = x + 1;

    let x = x * 2;

    println!("The value of x is: {}", x); // The value of x is: 12
}
```

Shadowing 
* occurs when the `let` keyword is used to create a brand new variable;
* allows us to change the type of a value but reuse the same name (spares such variable names as `spaces_str` and `spaces_num`):
```
let spaces = "   "; // string type
let spaces = spaces.len(); // number type
```

Compare to the result of using `mut` for this purpose:
```
let mut spaces = "   ";
spaces = spaces.len();
```

This results in a compile-time error:
```
error[E0308]: mismatched types
 --> src/main.rs:3:14
  |
3 |     spaces = spaces.len();
  |              ^^^^^^^^^^^^ expected &str, found usize
  |
  = note: expected type `&str`
             found type `usize`
```