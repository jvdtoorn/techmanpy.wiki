This section provides a reference and explanation of all `techmanpy` library functions. It is split into three subsections:
1. Functions to interact with the [TMFlow Server](https://github.com/jvdtoorn/techmanpy/wiki/TMFlow-Server), used to get and set internal parameters
2. Functions to query the [Project Status](https://github.com/jvdtoorn/techmanpy/wiki/Project-Status)
3. Functions to send motion commands using the [External Script](https://github.com/jvdtoorn/techmanpy/wiki/External-Script) interface

This page will explain general characteristics of the library, and explain common concepts.

## Setting up a `techmanpy` connection
The code for setting up a connection is the same for all different protocols:
```Python
#!/usr/bin/env python

import asyncio
import techmanpy
from techmanpy import TechmanException

async def main():
   try: 
      async with techmanpy.connect_<protocol>(<args>) as conn:
         # connection established
         ...
   except TechmanException as e: print(e) # connection could not be established

try: asyncio.run(main())
except KeyboardInterrupt: pass # user interrupted with Ctrl+C
```
Three important qualities can immediately be noticed:
1. `techmanpy` uses `asyncio` for all communication. This means that it must run in an `async` function in which communication calls have to use the `await`' keyword.
2. A connection object is created using an [asynchronous context manager](https://www.python.org/dev/peps/pep-0492/#asynchronous-context-managers-and-async-with), characterized by the `async with ... as ...:` syntax. This ensures that all connections are gracefully shutdown, and not kept open if unnecessary.

## Handling errors
As could be seen in the previous example, all `techmanpy` related errors can be catched as a `TechmanException`. It encapsulates connection, packet and protocol related errors. Specifically the following subexceptions exist:
- `TMConnectError`, which is thrown when ...

TODO
- Write about exceptions
- Explain the different motion commands
- Explain queue tags