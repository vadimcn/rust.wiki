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

## Semantics

This is used as follows:
```
let coroutine = [&|~|@] (a1:A1, a2:A2, a3: A3) {
    ...
    let mut i = 10
    while i >= 0 {
        ...
        let (b1,b2,...) = yield y1;
        ...
        let (c1,c2,...) = yield y2;
        ...
        i = i - 1;
    }
    ...
    result
}

loop {
    let result = coroutine(<arg1>, <arg2>, <arg3>);
    match result {
        Yield(x) => { ... };
        Return(y) => break; // reached the end of the co-routine
    } 
    count = count + 1;
}
```

The type of a closure is ```[&|~|@] fn (A1, A2, ...) -> CoResult<Y,R>```, where:
**Y** is the super-type of all yielded values, i.e. `y1`, `y2`,
**R** is the type of `result`, 
and **CoResult** is defined as follows:
```
enum CoResult<Y,R> {
    Yield<Y>,
    Return<R>
}
```

The first time `coroutine` is called, execution starts at the top, and arguments are assigned to a1, a2 and a3.  When execution reaches the first **yield** statement, control is returned to the caller, and the result is `Yield(<value being yielded>)`, in this case `Yield(y1)`.

The second time `coroutine` is called, execution resumes from the last **yield** expression, and the result of the **yield** is a tuple containing parameters passed in.

And so on.   When execution reaches end of the co-routine body, it returns for the last time, passing back value of the tail expression wrapped in Return(), i.e. `Return(result)`.



## 'Physics' of co-routines

The above example is translated into something like this (if Rust supported **goto** statements):

struct Closure {
    int state;
    int i;
}

impl Closure {
    fn invoke(&mut self, a: int) {
        match (state) {
            0 => goto state_0;
            1 => goto state_1;
        }

    state_0:
        let self.i = a;
        while self.i < 100 {
            self.state = 1;
            return Yield(self.i);
    state_1:
            let inc = a;
            self.i = self.i + inc;
        }
        return Return(self.i.to_str());
    }
}

The first time this closure is invoked

**coro** creates a closure with the following signature:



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

Iterator adapter
```
impl<'self, T> Iterator<T> for &'self fn() -> CoResult<T,()> {
    fn next(&mut self) -> Option<T> {
        match (*self)() {
            Yield(x) => Some(x),
            Return(*) => None
        }
    }
}
```

```
impl<'self,T> ImmutableVector<'self, T> for &'self [T] {
    fn iter(self) -> Iterator<'self, T> {
        coro {
            let mut i = 0;
            while i < self.len() {
                yield self[i];
            }
        }
    }
}
```
