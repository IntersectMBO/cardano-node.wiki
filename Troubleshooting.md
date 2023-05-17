Compiler errors given by `oops` can be a somewhat obscure.  This page is to document those errors and how to respond to them.

```
example4 :: ExceptT Int IO Int
example4 = OO.runOopsInExceptT @Int (OO.throw True)
------
src/Examples.hs:334:39: error:
    • Uh oh! I couldn't find Bool inside the variant!
      If you're pretty sure I'm wrong, perhaps the variant type is ambiguous;
      could you add some annotations?
    • In the second argument of ‘OO.runOopsInExceptT’, namely
        ‘(OO.throw True)’
      In the expression: OO.runOopsInExceptT @Int (OO.throw True)
      In an equation for ‘_example4’:
          _example4 = OO.runOopsInExceptT @Int (OO.throw True)
    |
334 | _example4 = OO.runOopsInExceptT @Int (OO.throw True)
    |                                       ^^^^^^^^^^^^^
```

This means that the context of the expression `(OO.throw True)` does not have `Bool` in the variant's type list.  You can find out what types are in the type list by placing a type hole (for example `_u`) in the expression's place.  Doing so yields the following:

```
example4 :: ExceptT Int IO Int
example4 = OO.runOopsInExceptT @Int _u
-----
src/Examples.hs:334:38: error:
    • Found hole: _u :: ExceptT (Variant '[Int]) IO Int
      Or perhaps ‘_u’ is mis-spelled, or not in scope
    • In the second argument of ‘OO.runOopsInExceptT’, namely ‘_u’
      In the expression: OO.runOopsInExceptT @Int _u
      In an equation for ‘_example4’:
          _example4 = OO.runOopsInExceptT @Int _u
    • Relevant bindings include
        _example4 :: ExceptT Int IO Int (bound at src/Examples.hs:334:1)
    |
334 | _example4 = OO.runOopsInExceptT @Int _u
    |                                      ^^
```

We are trying to create a value of type `Variant '[Int]` from a value of type `Bool` which won't work.

In the context of error handling, this means the context does not handle errors of type `Bool`, but an error of type `Bool` is thrown.  You can fix this by:

* making the context handle this error
* handle this error here
* modify the expression to not throw this error
