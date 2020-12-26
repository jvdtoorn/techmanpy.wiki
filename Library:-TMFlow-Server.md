The TMFlow server makes it possible to query and update the internal parameters of the robot. Besides that, it broadcasts the full state configuration to all connected clients at a high frequency.

To see all available internal parameters, go to `Settings > Connection > Ethernet Slave > Configuration` in TMFlow.

To setup a connection with the TMFlow server:
```Python
#!/usr/bin/env python

import asyncio
import techmanpy
from techmanpy import TechmanException

async def main():
   try: 
      async with techmanpy.connect_svr(robot_ip, [client_id, conn_timeout]) as conn:
         # connection established
         ...
   except TechmanException as e: print(e) # connection could not be established

try: asyncio.run(main())
except KeyboardInterrupt: pass # user interrupted with Ctrl+C
```
Arguments for `techmanpy.connect_svr()`:
- `robot_ip: str` | _mandatory kwarg_  
The IP address of the robot
- `client_id: str` | _optional kwargs, default = 'SVRpy'_  
The used identifier of this client (use a custom value when using multiple clients at the same time)
- `conn_timeout: int (s)` | _optional kwarg, default = 3_  
The duration before a connection attempt times out

Given the connection object `conn`, various actions can be performed. These will now be discussed.

## Subscribing to the broadcast
To subscribe to the broadcast stream:
```Python
def on_params(params):
   # broadcasted parameters received
   ...

conn.add_broadcast_callback(on_params)
await conn.keep_alive()
```
- `params: dict(str, obj)` | _mandatory arg_  
The internal parameters that are broadcasted, along with their values. The values can be any of `str`, `int`, `float`, `bool`

Don't forget to add `await conn.keep_alive()`, otherwise the program will directly terminate.

## Querying internal parameters
To query a specific internal parameter:
```Python
robot_model = await conn.get_value(item)
```
- `item: str` | _mandatory arg_  
The internal parameter that is queried

Returns the requested value, can be any of `str`, `int`, `float`, `bool`.

\
To query multiple internal parameters:
```Python
params = await conn.get_values(items)
```
- `items: set(str)` | _mandatory arg_  
The internal parameters that are queried

Returns `dict(str, obj)` containing the requested internal parameters along with their values. The returned values can be any of `str`, `int`, `float`, `bool`.

## Setting internal parameters
To set a specific internal parameter:
```Python
await conn.set_value(key, value)
```
- `key: str` | _mandatory arg_  
The internal parameter name
- `value: obj` | _mandatory arg_  
Can be any of `str`, `int`, `float`, `bool`.

\
To set multiple internal parameters:
```Python
await conn.set_values(items)
```
- `items: dict(str, obj)` | _mandatory arg_  
The internal parameters that must be set, along with their new values. The set values can be any of `str`, `int`, `float`, `bool`.