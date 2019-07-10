
### Examples
---

#### Decorate using single function
###### Function: dec[original function; decorator function]
###### Example: Time the Function
```
    q) f:{[a;b]a*b}  / original function
    q) / timer function to decorate f
    q) timef:{a:.z.t; 
              r:x . y; / execute original function f
              show "Time taken:",string .z.t-a; 
              r} 
    q) .qudec.dec[`..f;`..timef]  / decorate f with timef
    q)f[3;4]
      "Time taken:00:00:00.000"
      12
    
```

#### Decorate using multiple functions
###### Function: dec[original function; list of decorator functions]
###### Example: Logging and timing the Function

Decorators functions are applied in reverse order. Last function in the decorator list will be executed first and so on.
```
    q) f:{[a;b]a*b}  / original function
    q) / timer function to decorate `f`
    q) timef:{a:.z.t; 
              r:x . y; / execute original function f
              show "Time taken:",string .z.t-a; 
              r} 
    q) / logging function in log namespace to decorate f
    q) .log.info:{  show "Running Function"; 
              r:x . y; / execute original function f
              show "Function completed"; 
              r} 
    q) .qudec.dec[`..f;`..timef`.log.info]  / decorate f with timef and .log.info . Function .log.info will be executed first.
    q)f[3;4]
      "Running Function"
      "Time taken:00:00:00.000"
      "Function completed"
      12
    
```


#### Undecorate - Remove a Decorator Function By Name
Removes the mentioned decorator function from the list of decorator functions to apply on an original function.

This is useful to remove any decorator function which will stop executing it on an original function. The function does not need to be the first or last function.

###### Function: undec[original function; decorator function]
###### Example: Remove timef function from example mentioned in section- Decorate using multiple functions
```
    q) f:{[a;b]a*b}  / original function
    q) .qudec.undec[`..f;`..timef]  / remove timef function from decorators list of f .
    q) f[3;4]
      "Running Function"
      "Function completed"
      12
    
```

#### Undecorate - Remove multiple Decorator Functions By Name
Accepts list of decorator functions to stop executing on an original function.

###### Function: undec[original function; list of decorator functions]
###### Example: Remove timef and .log.info function from example mentioned in section- Decorate using multiple functions
```
    q) f:{[a;b]a*b}  / original function
    q) .qudec.undec[`..f;`..timef`.log.info]  / remove timef and .log.info function from decorators list of f .
    q) f[3;4]
      12
    
```

#### Undecorate - Remove first N Decorator Functions
Accepts a number and will remove those many decorator functions from top(which executes first) of the list of functions to apply on an original function.

This is useful to remove top 'n' functions directly without mentioning the name which shortens the code.

###### Function: undec[original function; number]
###### Example: Remove timef and .log.info function from example mentioned in section- Decorate using multiple functions
```
    q) f:{[a;b]a*b}  / original function
    q) .qudec.undec[`..f;2]  / remove top 2 functions .log.info and timef from decorators list of f .
    q) f[3;4]
      12
    
```