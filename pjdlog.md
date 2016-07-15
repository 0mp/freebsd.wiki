# Add pjdlog to your project

1. Copy `/contrib/openbsm/bin/auditdistd/pjdlog.*` to your project.
2. Add `pjdlog.c` to your make file (probably something like `SRCS+=  pjdlog.c` should work).
3. You'll probably be facing 
 
# Usage

## Debug level

The lower the debug log level is the more important it is important.

### Example 1

```
pjdlog_debug_set(1); 
pjdlog_debug(1, "a");
pjdlog_debug(2, "b");
``` 

prints 

> a

### Example 2

```
pjdlog_debug_set(2); 
pjdlog_debug(1, "a");
pjdlog_debug(2, "b");
``` 

prints 

> a

> b




## Simple usage example

```
#include "pjdlog.h"

int main() {
    // Initialize pjdlog to log into stderr.
    pjdlog_init(PJDLOG_MODE_STD); 

    // Enable debug logging. There will be only one level of debug messages.
    pjdlog_debug_set(1); 

    // Log.
    pjdlog_debug(1, "aaa!!!111");

    // Close pjdlog.
    pjdlog_fini();
}
```