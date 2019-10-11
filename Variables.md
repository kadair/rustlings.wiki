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
* can only be set to a constant expression (not the result of a function call or any other value that is only computed at runtime).
```
const MAX_POINTS: u32 = 100_000;
```

