## New keywords 
This proposal introduces two new Rust keywords: **coro** and **yield** (yield is actually already reserved for this very purpose)

## Syntax
Declaration
```
param : ident [ ':' type ] ;
param_list : param [',' param ]* ;
coro_expr : 'coro' ident [ '(' param_list ')' ] [ '->' type ] block ;
```

Coroutine body may use the same statements as a normal lambda, plus **yield** statement:
```
yield_stmt : 'yield' [ expr ];
```

```
enum CoResult<S,T> {
    Yield<S>,
    Return<T>
}
```
Coroutines 

```
let c : = coro(arg : int] -> ~str {
    let a = yield 
}
```