PHP has a large library of standard functions. In Quercus they are implemented 
as Java code in modules (package `com.caucho.quercus.lib`). Quercus has
a sophisticated mechanism to look up the Java implementation
in a module class that corresponds to a PHP function call based on reflection. It uses annotations
to configure that translation.

We have extended that translation mechanism to enable lifting of library functions.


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