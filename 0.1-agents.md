requests in this library are made through a `Handler()`, facilitated by an `Agent{}`. from here on out, the documentation assumes you have included the following code prior to making any requests:

```
import (
    "github.com/go-schwab/trader"
)

agent := trader.Initiate()
```