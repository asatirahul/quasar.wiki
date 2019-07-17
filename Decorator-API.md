### Decorator API
---
Decorator API provides the **Python Decorator** type functionality for KDB.

Decorator in simple way is a function which extends the other functions behaviour without modifying their code.

#### Contents
---
* [Writing a Decorator](#writing-a-decorator)
* [Quick Start Examples](https://github.com/asatirahul/quasar/wiki/Decorator-Examples)

#### Writing a Decorator
---
A decorator function will be passed 2 arguments. By default they will be in `x` and `y` variables if named parameters are not used. 

**First Parameter `x` ->** It will be the function name (symbol) which will be called by decorator. This function could either be the next decorator in the chain or the actual wrapped function. 

**Second Parameter `y` ->** This is the list of arguments to be passed to the function in `x`.

**Decorator Function Structure**

Decorator can have any valid KDB code inside it. Only important thing is that it should return the result of the call `x . y` at the end. This will make sure that the final result will be the result from original wrapped function.

###### Example using default parameters(x,y)

```
    q) my_decorator:{ 
           // write some code here before the next function call
           result: x . y // apply input function to input args
          // write some code here after the next function call
          result  // Return - Always return this result 
        }
```