
### Examples
---

#### Decorate using single function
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

##### Decorate using multiple functions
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