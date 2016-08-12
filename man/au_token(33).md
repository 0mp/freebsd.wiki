Implementation
==============

`au_to_exec_args(3)`
-------------------

Although the parameter of this function is not const the function does not
_consume_ the passed arguments in contrast to `au_to_zonename(3)` which takes
`const char *` as an argument.
