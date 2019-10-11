# Control flow in Rust

## If/Else

The syntax of an if-else statement:
```
fn main() {
    let number = 3;

    if number < 5 {
        println!("condition was true");
    } else {
        println!("condition was false");
    }
}
```

Note that if the condition is not a `bool`, you get an error:
```
fn main() {
    let number = 3;

    if number {
        println!("number was three");
    }
}
```
The `if` condition evaluates to the value `3`:

```
error[E0308]: mismatched types
 --> src/main.rs:4:8
  |
4 |     if number {
  |        ^^^^^^ expected bool, found integral variable
  |
  = note: expected type `bool`
             found type `{integer}`
```

**Rust does not try to convert non-Boolean types to Boolean** (there are no truthy/falsey values). A Boolean must always be explicitly provided to the `if` statement.

Rust does not run further `else` or `if else` statements if it finds a true condition. It simply executes the first body for which the condition is `true`.

Since `if` is an expression, it can be used on the right side of a `let` statement:
```
fn main() {
    let condition = true;
    let number = if condition {
        5
    } else {
        6
    };

    println!("The value of number is: {}", number);
}
```

The values of each arm of the `if` must be the same type:
```
fn main() {
    let condition = true;

    let number = if condition {
        5
    } else {
        "six"
    };

    println!("The value of number is: {}", number);
}
```
This gives
```
error[E0308]: if and else have incompatible types
 --> src/main.rs:4:18
  |
4 |       let number = if condition {
  |  __________________^
5 | |         5
6 | |     } else {
7 | |         "six"
8 | |     };
  | |_____^ expected integral variable, found &str
  |
  = note: expected type `{integer}`
             found type `&str`
```

This doesn't work because Rust needs to know at compile time what type the `number` variable is, so that it can verify that its type is valid wherever `number` is used. **The above would only work if the type of `number` were determined at runtime.**

## Loops
```
fn main() {
    loop {
        println!("again!");
    }
}
```

You can place the `break` keyword within the loop to tell the program when to stop executing the loop. 

The value after the `break` expression can be returned out of the loop:
```
fn main() {
    let mut counter = 0;

    let result = loop {
        counter += 1;

        if counter == 10 {
            break counter * 2;
        }
    };

    println!("The result is {}", result); // The result is 20
}
```

The `while` construct allows running a loop while a condition is true:
```
fn main() {
    let mut number = 3;

    while number != 0 {
        println!("{}!", number);

        number -= 1;
    }

    println!("LIFTOFF!!!");
}
```

A `for` loop can be used to loop over the elements of a collection, such as an array:
```
fn main() {
    let a = [10, 20, 30, 40, 50];

    for element in a.iter() {
        println!("the value is: {}", element);
    }
}
```

This is less error-prone than `while` for this situation, since the program can "panic" if the index length is incorrect. Using `while` is also slow, since the compiler adds runtime code for every conditional check on every iteration through the loop. Using `for` keeps the program from going beyond the length of the array or not going far enough (you don't need to know the length of the array). 

**The `for` loop is the most commonly used loop construct in Rust and is often used instead of the other constructs**:
```
fn main() {
    for number in (1..4).rev() {
        println!("{}!", number);
    }
    println!("LIFTOFF!!!");
}
```

