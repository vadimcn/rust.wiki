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

This is used as follows:
```
let co_closure = [&|~|@] (arg1:A1, arg2:A1 ...) {
    ...
    let (a1,a2,...) = yield y1;
    ...
    let (b1,b2,...) = yield y2;
    ...
    result
}
```

The type of a closure is ```[&|~|@] fn (A1, A2, ...) -> CoResult<Y,R>```, where:
`Y` is the super-type of all yielded values, i.e. y1, y2,
`R` is the type of the return value, 
and `CoResult` is defined as follows:
```
enum CoResult<S,T> {
    Yield<S>,
    Return<T>
}
```

## Semantics

Coroutine is translated into a closure

Let's say we have the following example:
```
fn main() {
    let co_fn = coro(a: int) {
        let mut i = a;
        while i < 100 {
            let inc = yield i;
            i = i + inc;
        }
        return i.to_str();
    }
}

```
The signature of co_fn is ```&fn(a:int) -> CoResult<int,~str>```

``` 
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
