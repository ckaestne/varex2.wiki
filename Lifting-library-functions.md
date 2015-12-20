PHP has a large library of standard functions. In Quercus they are implemented 
as Java code in modules (package `com.caucho.quercus.lib`). Quercus has
a sophisticated mechanism to look up the Java implementation
in a module class that corresponds to a PHP function call based on reflection. It uses annotations
to configure that translation.

We have extended that translation mechanism to enable lifting of library functions.
There are three modes how a library function can be called:

  * Lifted variational library functions are marked with the `@VVariational` annotation and receive variational parameters (all parameters!) and return variational results. They are fully implemented in a variational style.
  * Side-effect-free library functions may simply be called multiple times. That is, they do not need to be lifted, but can be lifted to enable more efficient implementations. For a function marked with annotation `@VSideeffectFree`, the system will call this function with plain values for combination of inputs and aggregate the plain results into a corresponding variational result.
  * By default (without any extra annotations) library functions are called with plain parameters and return plain results. If one attempts to call them with variational values, a runtime exception is thrown and one of the first two strategies is needed to lift the function.


To lift library functions, add the `@VVariational` annotation, a `FeatureExpr ctx` parameter and rewrite *all* types from `T` to `V<? extends T>`. In addition @VParamType annotations are needed unfortunately, such that the system can translate types correctly despite Java's type erasure. The context parameter is optional (just as the environment parameter) and will be provided by the system if the function has it. The context parameter must be the first parameter of the function after the environment parameter, or the first parameter overall if no environment parameter is used.

For example 

```java
    public Value foo(StringValue value)
```

should can be lifted as

```java
    @VSideeffectFree
    public Value foo(StringValue value)
````

if it can be called repeatedly or as

```java
    @VVariational
    public @VParamType(Value.class) V<? extends Value> foo(
        FeatureExpr ctx,
        @VParamType(StringValue.class) V<? extends StringValue> value)
```

while the function body in the latter case needs to be lifted as well with the common `vmap` and `vflatMap` operations, of course. 