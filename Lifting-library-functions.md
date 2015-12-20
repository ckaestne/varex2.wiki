To lift library functions, add the `@VVariational` annotation, a `FeatureExpr ctx` parameter (as first parameter or second if `Env env` is the first) and rewrite all types from `T` to `V<? extends T>`. In addition @VParamType annotations are needed unfortunately.

For example 

```java
    public Value array_copy_recursive(Value value)
```

should can be lifted as

```java
    @VVariational
    @VParamType(Value.class)
    public V<? extends Value> array_copy_recursive(
                                 FeatureExpr ctx,
                                 @VParamType(Value.class) V<? extends Value> value)
```

while the function body, of course, needs to be lifted as well with the common `vmap` and `vflatMap` operations. Dealing with conditional entries `ArrayValueImpl.foldRight` might be a very useful function.