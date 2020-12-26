As read in [Robot Preparation](https://github.com/jvdtoorn/techmanpy/wiki/Robot-Preparation), the TMFlow server makes it possible to query and update the internal parameters of the robot. Besides that, it broadcasts the full state configuration to all connected clients at a high frequency.

To see all available internal parameters, go to `Settings > Connection > Ethernet Slave > Configuration` in TMFlow.

To setup a connection with the TMFlow server:
```Python
#!/usr/bin/env python

import asyncio
import techmanpy
from techmanpy import TechmanException

async def main():
   try: 
      async with techmanpy.connect_svr(robot_ip='<robot IP address>') as conn:
         # connection established
         ...
   except TechmanException as e: print(e) # connection could not be established

try: asyncio.run(main())
except KeyboardInterrupt: pass # user interrupted with Ctrl+C
```

Given the connection object `conn`, various actions can be executed. These will now be discussed.

## Subscribing to the broadcast
To subscribe to the broadcast stream:
```Python
def on_params(params):
   # broadcasted parameters received
   ...
conn.add_broadcast_callback(on_params)
await conn.keep_alive()
```
Once a new broadcast message is received, the `on_params` function will be called with a dictionary containing all internal parameters.

Don't forget to add `await conn.keep_alive()`, otherwise the program will directly terminate.

## Querying internal parameters
To query a specific internal parameter:
```Python
robot_model = await conn.get_value('Robot_Model')
```

To query multiple internal parameters:
```Python
params = await conn.get_values({'Robot_Link', 'System_Uptime'})
```

## Setting internal parameters
To set a specific internal parameter:
```Python
await conn.set_value('Camera_Light', 1)
```

To set multiple internal parameters:
```Python
await conn.set_values({'Camera_Light': 1, 'Robot_Base': 'NOTOOL'})
```