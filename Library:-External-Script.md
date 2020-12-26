The external script interface makes it possible to send commands to the robot, e.g. executing a certain motion or changing the motion frame of reference (base).

To setup a connection with the external script interface:
```Python
#!/usr/bin/env python

import asyncio
import techmanpy
from techmanpy import TechmanException

async def main():
   try: 
      async with techmanpy.connect_sct(robot_ip, client_id, conn_timeout, suppress_warns) as conn:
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
- `suppress_warns: bool` | _optional kwargs, default = False_
Suppress warnings, which normally get printed to the console

Given the connection object `conn`, various actions can be performed. These will now be discussed.

#### Transaction
To send multiple commands as a whole, a transaction can be used:
```Python
trsct = conn.start_transaction()
trsct.do_some_command()
trsct.do_another_command()
await trsct.submit()
```
As can be seen, the commands themselve don't have to be awaited, as they are locally stored in the transaction buffer. 

Calling `submit` on the transaction object will flush the buffer and send all commands as one packet. This ensures that either all commands are executed, or not at all.

The commands that can be called on a transaction object are exactly the same as the commands that can be called on the connection object directly. The only important difference is that transaction commands are _not_ executed directly (so don't need the `await` keyword), whereas connection commands _are_ directly executed (do need the `await` keyword).

## Queue tags
TODO: add description of queue tags

<br>
To set a new queue tag:
```Python
await conn.set_queue_tag(tag_id, wait_for_completion)
```
- `tag_id: int` | _mandatory arg_
The queue tag identifier
- `wait_for_completion: bool` | _optional kwarg, default = False_
Wait with returning until the queue tag completes

<br>
To wait for a previously set queue tag:
```Python
await conn.wait_for_queue_tag(tag_id, timeout)
```
- `tag_id: int` | _mandatory arg_
The queue tag identifier
- `timeout: int (ms)` | _optional kwarg, default = -1_
The duration after which the waiting times out. Setting this value to -1 indicates no time out

## Project execution
To pause an ongoing project:
```Python
await conn.pause_project()
```

To resume a paused project:
```Python
await conn.resume_project()
```

## Motion Parameters
To set the motion frame of reference (base) to an existing configuration:
```Python
await conn.set_base(base)
```
- `base: string` | _mandatory arg_
Identifier of a base in TMFlow

<br>
To set the motion frame of reference (base) to a custom configuration:
```Python
await conn.set_base(base)
```
- `base: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_
Frame of reference which will be set as the base

<br>
To set the tool center point (TCP):
```Python
await conn.set_tcp(tcp, weight, inertia)
```
- `tcp: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]`: _mandatory arg_
Motion goal expressed in point and rotation
- `weight: float (kg)`, _optional kwarg, default = None_
The weight of the tool
- `inertia ([IX, IY, IZ, X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)])`: _optional kwarg, default = None_
Tool's moment of inertia and its frame of reference

<br>
To set the load weight:
```Python
await conn.set_load_weight(weight)
```
- `weight: float (kg)`: _mandatory arg_
The weight of the tool in kilograms

## Motion
### PVT
TODO: add description of PVT (?)

To execute a PVT path of points:
```Python
trsct = conn.start_transaction()
trsct.enter_point_pvt_mode()

# Add multiple PVT points
trsct.add_pvt_point(tcp_point_goal, tcp_point_velocities_goal, duration)
...

trsct.exit_pvt_mode()
await trsct.submit()
```
- `tcp_point_goal: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]`: _mandatory arg_
Motion goal expressed in point and rotation
- `weight: float (kg)`, _optional kwarg, default = None_
If specified, the weight of the tool
- `inertia ([IX, IY, IZ, X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)])`: _optional kwarg, default = None_
If set, tool's moment of inertia and its frame of reference

<br>
To execute a PVT path of joint angles:
```Python
trsct = conn.start_transaction()
trsct.enter_joint_pvt_mode()

# Add multiple PVT joint angles
trsct.add_pvt_joint_angles(joint_angles_goal, joint_angle_velocities_goal, duration)

trsct.exit_pvt_mode()
await trsct.submit()
```