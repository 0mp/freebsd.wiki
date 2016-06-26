# Usage

## Debug level

The lower the debug log level is the more important it is important.

# Example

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