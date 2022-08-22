The macrotool utility introduces some optional convenience functions to help make macros easier to read and write.

| Statement                         | Is equivalent to...                 |                               
|-----------------------------------|-------------------------------------|
| `$(name)`                         | `{VARIABLE}name~`                   | 
| `append(name, new)`               | `{ASSIGN}name~${VARIABLE}name~new~` | 

`FIXME`