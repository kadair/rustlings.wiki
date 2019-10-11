# Functions in Rust

* Use snake case for function and variable names.
* Where a function is defined does not matter, and lines are executed in the order in which they appear in the `main` function.
* In function signatures, the type of each parameter **must** be declared. This means the compiler almost never needs you to use function definitions elsewhere in the code.
* Function bodies are made up of a series of statements optionally ending in an expression.
    * A **statement** is an instruction that performs some action and does not return a value (e.g., `let y = 6`). **A `let` assignment does NOT return the value of the assignment.**
    * An **expression** evaluates to a value (e.g., `5 + 6`). **Calling a function or macro is an expression, and blocks used to create scopes, `{}`, are expressions.**
    * **Expressions do not include ending semi-colons. Adding a semi-colon turns it into a statement**

Example syntax:

```
fn main() {
    println!("Hello, world!");

    another_function();
}

fn another_function() {
    println!("Another function.");
}
```
```
$ cargo run
   Compiling functions v0.1.0 (file:///projects/functions)
    Finished dev [unoptimized + debuginfo] target(s) in 0.28 secs
     Running `target/debug/functions`
Hello, world!
Another function.
```

Parameter syntax:
```
fn main() {
    another_function(5);
}

fn another_function(x: i32) {
    println!("The value of x is: {}", x); // The value of x is 5
}
```

The declaration of `another_function` has one parameter named `x`, the type of which is specified as `i32`. The value `5` is the argument in the call to `another_function` in the `main` function.

Statements and expressions example:
```
fn main() {
    let x = 5;

    let y = {
        let x = 3;
        x + 1
    };

    println!("The value of y is: {}", y);
}
```
The block expression evaluates to `4`, which gets bound to `y` as part of the `let` statement. Note the `x + q` line without an ending semi-colon (it's an expression, not a statement).

Function return value example:
```
fn five() -> i32 {
    5 // return value, an expression (no semi-colon)
}

fn main() {
    let x = five();

    println!("The value of x is: {}", x);
}
```

Another example:
```
fn main() {
    let x = plus_one(5);

    println!("The value of x is: {}", x);
}

fn plus_one(x: i32) -> i32 {
    x + 1; // note the semi-colon that leads to the error below!!!
}
```
Results in this error:
```
error[E0308]: mismatched types
 --> src/main.rs:7:28
  |
7 |   fn plus_one(x: i32) -> i32 {
  |  ____________________________^
8 | |     x + 1;
  | |          - help: consider removing this semicolon
9 | | }
  | |_^ expected i32, found ()
  |
  = note: expected type `i32`
             found type `()` // an empty tuple, indicating no value is returned
```

The core issues with this code are the following:
* The definition of `plus_one` says it will return an `i32`, but statements don't evaluate to a value;
* Nothing is returned, which contradicts the function definition and results in an error.