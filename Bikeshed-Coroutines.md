## New keywords 
This proposal introduces two new Rust keywords: **coro** and **yield** (yield is actually already reserved for this very purpose)

## Syntax
Declaration
```
param : ident [ ':' type ] ;
param_list : param [',' param ]* ;
coro_expr : 'coro' ident [ '(' param_list ')' ] [ '->' type ] block ;
```

Coroutine body may use the same statements as a normal lambda function, but also a **yield** statement:
```
yield_stmt : 'yield' [ expr ] ;
```

Usage of co-routine is similar to a normal lambda:
```
let cofn = coro(arg : A] { /* body */ }
```
The type of cofn is `~fn<S> CoResult<S,T>`, where CoResult is defined as follows:
```
enum CoResult<S,T> {
    Yield<S>,
    Return<T>
}
```

## Applications

### Iterators

```
impl<T> Iterator<T> for 
Example: 
```
let counter : ~fn(int) -> int = coro(max) {
    let i = 0;
    while i < max {
        i += yield i;
    }
}
