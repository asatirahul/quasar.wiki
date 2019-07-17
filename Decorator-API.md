### Decorator API
---
Decorator API provides the **Python Decorator** type functionality for KDB.

Decorator in simple way is a function which extends the other functions behaviour without modifying their code.

#### Contents
---
* [Writing a Decorator](#writing-a-decorator)
* [Decorators Execution Order](#decorators-execution-order)
* [Quick Start Examples](https://github.com/asatirahul/quasar/wiki/Decorator-Examples)
* [Use Cases](#use-cases)
    * [Logging Table Updates](#logging-table-updates)
    * [Timing Functions](#timing-functions)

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

#### Decorators Execution Order
---
If there are multiple decorators applied to a function either in one call or multiple calls, then the last applied decorator function will be executed first and then second last and so on. At the last, original wrapped function will be called.

###### Example
```
    q) dec1:{show "Decorator 1"; x . y}
    q) dec2:{ show "Decorator 2"; x . y}
    q) f:{x+y}
    q).qudec.dec[`..f;`..dec1]
    q).qudec.dec[`..f;`..dec2]
    q) // or single call equivalent- .qudec.dec[`..f;`..dec1`..dec2]
    q)f[3;4]
    "Decorator 2"
    "Decorator 1"
    7
```

#### Use Cases
Some examples where decorators might be useful.

##### Logging Table Updates
```
  q) .log.info:{args:.qudec.getOrigA (x;y);
                show "Updating table:",string args 0;
                show "Total number of rows to insert:",string count args 1;
                x . y  }
  q) upd:{[tbl;data] tbl insert data}
  q) .qudec.dec[`..upd;`.log.info]
  q)upd[`trade;data]
  "Updating table:trade"
  "Total number of rows to insert:2"
  4 5
```

##### Timing Functions
```
  q).log.time:{ fname:.Q.s1 .qudec.getOrigF (x;y);
                a:.z.t;
                r: x .  y;
                show "Time taken to execute function:",fname," is ",string[`int$.z.t-a]," milli seconds.";
                r}
  q) get_trade_data:{[s] select from trade where sym=s}
  q).qudec.dec[`..get_trade_data;`.log.time]
  q)get_trade_data[`VOD.l]
  "Time taken to execute function:`..get_trade_data is 0 milli seconds."  
   sym  sell .... 
   ---------
   `Vod.L   2 ....
```
