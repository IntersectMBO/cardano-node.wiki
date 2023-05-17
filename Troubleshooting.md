Compiler errors given by `oops` can be a somewhat obscure.  This page is to document those errors and how to respond to them.

## Example 1

```
example1 :: ExceptT Int IO Int
example1 = OO.runOopsInExceptT @Int (OO.throw True)
------
src/Examples.hs:2:39: error:
    • Uh oh! I couldn't find Bool inside the variant!
      If you're pretty sure I'm wrong, perhaps the variant type is ambiguous;
      could you add some annotations?
    • In the second argument of ‘OO.runOopsInExceptT’, namely
        ‘(OO.throw True)’
      In the expression: OO.runOopsInExceptT @Int (OO.throw True)
      In an equation for ‘example1’:
          example1 = OO.runOopsInExceptT @Int (OO.throw True)
    |
334 | example1 = OO.runOopsInExceptT @Int (OO.throw True)
    |                                       ^^^^^^^^^^^^^
```

This means that the context of the expression `(OO.throw True)` does not have `Bool` in the variant's type list.  You can find out what types are in the type list by placing a type hole (for example `_u`) in the expression's place.  Doing so yields the following:

```
example1 :: ExceptT Int IO Int
example1 = OO.runOopsInExceptT @Int _u
-----
src/Examples.hs:2:38: error:
    • Found hole: _u :: ExceptT (Variant '[Int]) IO Int
      Or perhaps ‘_u’ is mis-spelled, or not in scope
    • In the second argument of ‘OO.runOopsInExceptT’, namely ‘_u’
      In the expression: OO.runOopsInExceptT @Int _u
      In an equation for ‘example1’:
          example1 = OO.runOopsInExceptT @Int _u
    • Relevant bindings include
        example1 :: ExceptT Int IO Int (bound at Examples.hs:2:1)
    |
334 | example1 = OO.runOopsInExceptT @Int _u
    |                                     ^^
```

We are trying to create a value of type `Variant '[Int]` from a value of type `Bool` which won't work.

In the context of error handling, this means the context does not handle errors of type `Bool`, but an error of type `Bool` is thrown.  `oops` being a library for type-safe error handling does not allow code to have unhandled errors as that represents a bug in the code.

You can fix this error by:

* making the context handle this error
* handle this error here
* modify the expression to not throw this error

## Example 2

```
example2 :: ()
  => Monad m
  => CouldBe e Text
  => ExceptT (Variant e) m ()
example2 = OO.throw @Int 0
-----
src/Examples.hs:5:12: error:
    • Could not deduce (CouldBe e Int)
        arising from a use of ‘OO.throw’
      from the context: (Monad m, OO.CouldBeF e Text)
        bound by the type signature for:
                   example2 :: forall (m :: * -> *) (e :: [*]).
                               (Monad m, OO.CouldBeF e Text) =>
                               ExceptT (Variant e) m ()
        at src/Examples.hs:(5,1)-(5,29)
    • In the expression: OO.throw @Int 0
      In an equation for ‘example2’: _example = OO.throw @Int 0
    |
337 | example2 = OO.throw @Int 0
    |            ^^^^^^^^^^^^^^^
```

This means that the context of the expression `(OO.throw True)` does not have `Bool` in
the variant's type list `e`.  The type list `e` is parametric, so the way to specify
the type list `e` contains a type is to use the `CouldBe` constraint.  

You can find out what types are in the type list by placing a type hole (for example `_u`)
in the expression's place.  Doing so yields the following:

```
src/Examples.hs:337:12: error:
    • Found hole: _u :: ExceptT (Variant e) m ()
      Where: ‘e’, ‘m’ are rigid type variables bound by
               the type signature for:
                 _example :: forall (m :: * -> *) (e :: [*]).
                             (Monad m, CouldBe e Text) =>
                             ExceptT (Variant e) m ()
               at src/Examples.hs:(333,1)-(336,29)
      Or perhaps ‘_u’ is mis-spelled, or not in scope
    • In the expression: _u
      In an equation for ‘_example’: _example = _u
    • Relevant bindings include
        _example :: ExceptT (Variant e) m ()
          (bound at src/Examples.hs:337:1)
      Constraints include
        Monad m (from src/Examples.hs:(333,1)-(336,29))
        CouldBe e Text (from src/Examples.hs:(333,1)-(336,29))
      Valid hole fits include
        _example :: ExceptT (Variant e) m ()
          (bound at src/Examples.hs:337:1)
    |
337 | example2 = _u
    |            ^^
```

The constraints list shows `CouldBe e Text`, so we know the typelist `e` contains `Text` but
there is no `CouldBe e Int`.

In the context of error handling, this error means that the function `example2` declares that
it throws `Text` and nothing else, but internally it calls a function that throws `Int`
without handling it.

You can fix this error by:

* declaring `examples2` also throws `Int` by adding `CouldBe e Int` to the constraint
  of the function
* handle the `Int` error so that it doesn't propagate out of the function
* modify the expression to not throw `Int`
