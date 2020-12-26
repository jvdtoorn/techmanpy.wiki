The project status interface makes it possible to query project related internal parameters. Specifically, it can be queried to check if the project is in a `Listen` node and if a certain queue tag has been completed (queue tags are explained on the [External Script](https://github.com/jvdtoorn/techmanpy/wiki/Library%3A-External-Script) page)

To setup a connection with the project status interface:
```Python
#!/usr/bin/env python

import asyncio
import techmanpy
from techmanpy import TechmanException

async def main():
   try: 
      async with techmanpy.connect_sta(robot_ip, [conn_timeout]) as conn:
         # connection established
         ...
   except TechmanException as e: print(e) # connection could not be established

try: asyncio.run(main())
except KeyboardInterrupt: pass # user interrupted with Ctrl+C
```
Arguments for `techmanpy.connect_sta()`:
- `robot_ip: str` | _mandatory kwarg_  
The IP address of the robot
- `conn_timeout: int (s)` | _optional kwarg, default = 3_  
The duration before a connection attempt times out

Given the connection object `conn`, various actions can be performed. These will now be discussed.

## Querying if project is in `Listen` node
```Python
in_listen_node = await conn.is_listen_node_active()
```
Returns `True` if the project is currently in a `Listen` node, otherwise it will return `False`.

## Querying queue tag status
To query the status of queue tag `3`:
```Python
tag_status = await conn.get_queue_tag_status(tag_id)
```
- `tag_id: int` | _mandatory arg_  
The queue tag identifier, any value between 1 and 15

Returns `True` if the queue up until the tag completed, otherwise it will return `False`.