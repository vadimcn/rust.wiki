## New keywords 
This proposal introduces two new Rust keywords: **coro** and **yield**.  

"yield" already a reserved keyword, and while, in principle, adding "coro" can be avoided(+), I think that co-routine behavior is different enough from regular lambdas to merit a new keyword for them.

(+) We could use the regular lambda syntax and infer that one is a co-routine by the presence of **yield** in its' body, the same way it's done in Python.

# Syntax
```
coro_expr : 'coro' ident [ '(' [ param_list ] ')' [ '->' type ] ] block ;
param_list : param [',' param ]* ;
param : ident [ ':' type ] ;
```
Coroutine body may include the same statements as a normal lambda function, with an addition of the **yield** expression:
```
yield_expr : 'yield' [ expr ] ;
```

## Example Usage

```
let coroutine = [&|~|@] coro (a1:A1, a2:A2, a3: A3) {
    ...
    let mut i = 10
    while i >= 0 {
        ...
        let (b1,b2,b3) = yield y1;
        ...
        let (c1,c2,c3) = yield y2;
        ...
        i -= 1;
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
}
```

# Semantics
The type of the closure in the example above is ```[&|~|@] fn (A1, A2, A3) -> CoResult<Y, R>```, where:
* A1,A2,A3 are the types of co-routine arguments and (A1,A2,A3) is the return type of **yield** expression in co-routine body,
* Y is the inferred super-type of all yielded values,
* R is the type of the tail expression of co-routine body, 
* CoResult is defined as follows:
```
enum CoResult<Y,R> {
    Yield<Y>,
    Return<R>
}
```

The first time `coroutine` is called, execution starts at the top, and passed parameters are assigned to a1, a2 and a3.  When execution reaches the first **yield** expression, control is returned to the caller, and the result is Yield(<value being yielded>), in this case `Yield(y1)`.

The second time `coroutine` is called, execution resumes immediately after the last executed **yield** expression, the value of which being a tuple containing parameters passed in by the caller.

And so on.   When execution reaches end of the co-routine body, it returns for the last time, passing back value of the tail expression wrapped in Return(), i.e. `Return(result)`.

Attempting to invoke co-routine after that will cause task abort.

# 'Physics' of co-routines

The above example is translated into something like this (assume for a second that Rust supports **goto** statement):
```
struct Closure {
    state : int;
    i : int;
}

impl Closure {
    pub fn invoke(&mut self, a1:A1, a2:A2, a3: A3) {
        match (self.state) {
            0 => goto state_0,
            1 => goto state_1,
            2 => goto state_2,
            _ => fail!("invalid state")
        }
      state_0:
        ...
        self.i = 10;
        while self.i >= 0 {
            ...
            self.state = 1;
            return Yield(y1);
          state_1:
            let (b1,b2,b3) = (a1, a2, a3);
            ...
            self.state = 2;
            return Yield(y2);
          state_2:
            let (c1,c2,c3) = (a1, a2, a3);
            ...
            self.i -= 1;
        }
        ...
        self.state = -1;
        return Return(result);
    }
}
```
And on the caller side:
```
let coroutine = ~Closure { state: 0 };

loop {
    let result = coroutine(arg1, arg2, arg3);
    match result {
        Yield(x) => { ... };
        Return(y) => break; // reached the end of the co-routine
    } 
}
```

## Implementation notes

I believe that for the most part, Rust compilation passes can treat co-routines just like normal lambdas, and
in the livenses checking, borrow checking, type inference, etc, passes **yield** expressions can be treated similarly 
to function calls.

Changes:
* Types of <expr> of all **yield** expressions are sub-typed to the Y type parameter of the co-routine return value.
* Type of tail expression is unified with the R type parameter of the co-routine return value.

During code generation:
* 'state' variable is added into the closure.
* Local variables whose lifetime straddles any **yield** expression are hoisted inth the closure.  Note that this only moves their storage location, lifetimes stay intact.
* A "master switch" is added at the top of the function to transfer control to the right location according to current state.
* **yield** expressions are transformed into the equivalent of
```
self.state = <N>;
return Yield(<expr>;
state_<N>:
```

* Tail expression is translated as `return Return(...)` 

## Send-ability

Although superficially it would seem that co-routine closures are invoked multiple times, semantically this is not so, because
resumptions continue at the point where execution was interrupted.  Co-coutines are similar to `once fn`'s

## Cleanup

When a "normal" lambda closure goes out of scope, Rust runs destructors for all of closure's fields.
With co-routines, liveness of locals hoisted into the closure depends on its' current state.  
If co-routine runs to completion, all is well, because locals will have been disposed of in the course of normal execution. 
However when co-routine closure gets destroyed "prematurely", some extra clean-up will be needed:

```
impl Drop for Closure {
    fn drop(&mut self) {
        match (self.state) {
            1 => { /* clean-up locals alive around state_1 */ },
            2 => { /* clean-up locals alive around state_2 */ }
            ...
            _ => ()
        }
    }
}

```



# Applications

## Iterators

With the help of the following adapter,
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
... we can implement collection iterator in "procedural" style:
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


## Async I/O

```

```
