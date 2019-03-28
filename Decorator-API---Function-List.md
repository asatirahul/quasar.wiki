<details>
<summary> dec </summary>

Decorate the function. It will change `value` of the function.

**Arg1:** (symbol) Function name(with namespace) to be decorated. 

**Arg2:** (symbol/symbol list) Decorator(function) name/list(with namespace).

**Return:** void

**Example:** ```q) .qudec.dec[\`..func1;\`.test.func2]```
</details>

<details>
<summary>undec </summary> 

Undecorate the function. If given an integer then will remove those many decorator functions from top of the list. If given symbol or symbol list then will remove those specific decorator functions from list.

**Arg1:** (symbol) Function name(with namespace) to be undecorated. 

**Arg2:** (symbol/symbol list/integer) Decorator(function) name/list(with namespace) to remove/undecorate.

**Return:** void

**Example:** ```q) .qudec.undec[\`..func1;\`.test.func2]```

             ```.qudec.undec[\`..func1;2]```
</details>

<details><summary>restore</summary>

Restore the original function by removing all decorators. It will also restore `value` of the function.

**Arg1:** (symbol) Function name(with namespace) to be restored. 

**Return:** void

**Example:** ```q) .qudec.restore[\`..func1]```
</details>

<details><summary> getOrigF </summary>

Returns original decorated function name inside decorator functions.

**Arg1:** First argument of decorator function.

**Arg2:** Second argument of decorator function.

**Return:** symbol

**Example:** 
</details>

<details><summary>getOrigA </summary>

Returns original decorated function arguments name list inside decorator functions.

**Arg1:** second argument of decorator function.

**Return:** symbol list

**Example:** 
</details>

<details><summary>getOrigFD </summary>

Returns original decorated function definition(`value` output) inside decorator functions.

**Arg1:** Full function name(with namespace)

**Return:** list(value output)

**Example:** q) .qudec.getOrigFD[`..f]
</details>

<details><summary>getDecs</summary>

Returns decorator list for current function.

**Return:** symbol list

**Arg1:** Full function name(with namespace)

**Example:** ```q) .qudec.getDecs[`..f]```
</details>