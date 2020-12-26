The external script interface makes it possible to send motion related commands to the robot.

To setup a connection with the external script interface:
```Python
#!/usr/bin/env python

import asyncio
import techmanpy
from techmanpy import TechmanException

async def main():
   try: 
      async with techmanpy.connect_sct(robot_ip, [client_id, conn_timeout, suppress_warns]) as conn:
         # connection established
         ...
   except TechmanException as e: print(e) # connection could not be established

try: asyncio.run(main())
except KeyboardInterrupt: pass # user interrupted with Ctrl+C
```
- `robot_ip: str` | _mandatory kwarg_  
The IP address of the robot
- `conn_timeout: int (s)` | _optional kwarg, default = 3_  
The duration before a connection attempt times out
- `suppress_warns: bool` | _optional kwargs, default = False_  
Suppress warnings, which normally get printed to the console

Given the connection object `conn`, various actions can be performed. These will now be discussed.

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

\
To set a new queue tag:
```Python
await conn.set_queue_tag(tag_id, [wait_for_completion])
```
- `tag_id: int` | _mandatory arg_  
The queue tag identifier
- `wait_for_completion: bool` | _optional kwarg, default = False_  
Wait with returning until the queue tag completes

\
To wait for a previously set queue tag:
```Python
await conn.wait_for_queue_tag(tag_id, [timeout])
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

## Motion parameters
To set the motion frame of reference (base) to an existing configuration:
```Python
await conn.set_base(base)
```
- `base: string` | _mandatory arg_  
Identifier of a base in TMFlow
  
\
To set the motion frame of reference (base) to a custom configuration:
```Python
await conn.set_base(base)
```
- `base: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Frame of reference which will be set as the base
  
\
To set the tool center point (TCP) to an existing configuration:
```Python
await conn.set_tcp(tcp, weight, inertia)
```
- `tcp: string` | _mandatory arg_  
Identifier of a tool center point in TMFlow
- `weight: float (kg)` | _optional kwarg, default = None_  
The weight of the tool
- `inertia: [IX, IY, IZ, X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _optional kwarg, default = None_  
Tool's moment of inertia and its frame of reference  
  
\
To set the tool center point (TCP) to a custom configuration:
```Python
await conn.set_tcp(tcp, weight, inertia)
```
- `tcp: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Tool center point expressed in point and rotation
- `weight: float (kg)` | _optional kwarg, default = None_  
The weight of the tool
- `inertia: [IX, IY, IZ, X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _optional kwarg, default = None_  
Tool's moment of inertia and its frame of reference  
  
\
To set the load weight:
```Python
await conn.set_load_weight(weight)
```
- `weight: float (kg)` | _mandatory arg_  
The weight of the tool in kilograms

## PVT motion
TODO: add description of PVT motion

\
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
- `tcp_point_goal: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Motion goal expressed in point and rotation
- `tcp_point_velocities_goal: [VX (mm/s), VY (mm/s), VZ (mm/s), VRX (deg/s), VRY (deg/s), VRZ (deg/s)]` | _mandatory arg_  
Motion velocity goal expressed in point and rotation
- `duration: float (s)` | _mandatory arg_  
Intended duration of the motion

\
To execute a PVT path of joint angles:
```Python
trsct = conn.start_transaction()
trsct.enter_joint_pvt_mode()

# Add multiple PVT joint angles
trsct.add_pvt_joint_angles(joint_angles_goal, joint_angle_velocities_goal, duration)

trsct.exit_pvt_mode()
await trsct.submit()
```
- `joint_angles_goal: [J1 (deg), J2 (deg), J3 (deg), J4 (deg), J5 (deg), J6 (deg)]` | _mandatory arg_  
Motion goal expressed in joint angles
- `joint_angle_velocities_goal: [VJ1 (deg/s), VJ2 (deg/s), VJ3 (deg/s), VJ4 (deg/s), VJ5 (deg/s), VJ6 (deg/s)]` | _mandatory arg_  
Motion velocity goal expressed in joint angles
- `duration: float (s)` | _mandatory arg_  
Intended duration of the motion

## PTP motion
TODO: Explanation of PTP motion

\
To move to an absolute point:
```Python
await conn.move_to_point_ptp(tcp_point_goal, speed_perc, acceleration_duration, [blending_perc, use_precise_positioning, pose_goal])
```
- `tcp_point_goal: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Motion goal expressed in point and rotation
- `speed_perc: float (%)` | _mandatory arg_  
The speed percentage at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending_perc: float (%)` | _optional kwarg, default = 0.0_  
The blending percentage for the motion
- `use_precise_positioning: bool` | _optional kwarg, default = False_  
Use precise positioning. This will result in a more accurate pose, but can cause more stress to the joints
- `pose_goal: [C1, C2, C3]` _optional kwarg, default = None_  
The joint angles pose goal (otherwise decided by TMFlow)

\
To move to a relative point offset:
```Python
await conn.move_to_relative_point_ptp(relative_point_goal, speed_perc, acceleration_duration, [blending_perc, relative_to_tcp, use_precise_positioning])
```
- `relative_point_goal: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Relative motion goal expressed in point and rotation offset
- `speed_perc: float (%)` | _mandatory arg_  
The speed percentage at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending_perc: float (%)` | _optional kwarg, default = 0.0_  
The blending percentage for the motion
- `relative_to_tcp: bool` | _optional kwarg, default = False_  
Move relative to the TCP. If not enabled, the active base will be used
- `use_precise_positioning: bool` | _optional kwarg, default = False_  
Use precise positioning. This will result in a more accurate pose, but can cause more stress to the joints

\
To move to absolute joint angles:
```Python
await conn.move_to_joint_angles_ptp(joint_angles_goal, speed_perc, acceleration_duration, [blending_perc, use_precise_positioning])
```
- `joint_angles_goal: [J1 (deg), J2 (deg), J3 (deg), J4 (deg), J5 (deg), J6 (deg)]` | _mandatory arg_   
Motion goal expressed in joint angles
- `speed_perc: float (%)` | _mandatory arg_  
The speed percentage at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending_perc: float (%)` | _optional kwarg, default = 0.0_  
The blending percentage for the motion
- `use_precise_positioning: bool` | _optional kwarg, default = False_  
Use precise positioning. This will result in a more accurate pose, but can cause more stress to the joints

\
To move to relative joint angles offset:
```Python
await conn.move_to_relative_joint_angles_ptp(relative_joint_angles_goal, speed_perc, acceleration_duration, [blending_perc, use_precise_positioning])
```
- `relative_joint_angles_goal: [J1 (deg), J2 (deg), J3 (deg), J4 (deg), J5 (deg), J6 (deg)]` | _mandatory arg_    
Relative motion goal expressed in joint angles offset
- `speed_perc: float (%)` | _mandatory arg_  
The speed percentage at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending_perc: float (%)` | _optional kwarg, default = 0.0_  
The blending percentage for the motion
- `use_precise_positioning: bool` | _optional kwarg, default = False_  
Use precise positioning. This will result in a more accurate pose, but can cause more stress to the joints

## Path motion
TOOD: Explanation of path motion

\
To move to an absolute point:
```Python
await conn.move_to_point_path(tcp_point_goal, velocity, acceleration_duration, [blending_perc])
```
- `tcp_point_goal: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Motion goal expressed in point and rotation
- `velocity: int (mm/s)` | _mandatory arg_  
The speed at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending_perc: float (%)` | _optional kwarg, default = 0.0_  
The blending percentage for the motion

\
To move to a relative point offset:
```Python
await conn.move_to_relative_point_path(relative_point_goal, velocity, acceleration_duration, [blending_perc, relative_to_tcp])
```
- `relative_point_goal: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Relative motion goal expressed in point and rotation offset
- `velocity: int (mm/s)` | _mandatory arg_  
The speed at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending_perc: float (%)` | _optional kwarg, default = 0.0_  
The blending percentage for the motion
- `relative_to_tcp: bool` | _optional kwarg, default = False_  
Move relative to the TCP. If not enabled, the active base will be used

\
To move to absolute joint angles:
```Python
await conn.move_to_joint_angles_path(joint_angles_goal, velocity, acceleration_duration, [blending_perc])
```
- `joint_angles_goal: [J1 (deg), J2 (deg), J3 (deg), J4 (deg), J5 (deg), J6 (deg)]` | _mandatory arg_   
Motion goal expressed in joint angles
- `velocity: int (mm/s)` | _mandatory arg_  
The speed at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending_perc: float (%)` | _optional kwarg, default = 0.0_  
The blending percentage for the motion

\
To move to relative joint angles offset:
```Python
await conn.move_to_relative_joint_angles_path(relative_joint_angles_goal, velocity, acceleration_duration, [blending_perc])
```
- `relative_joint_angles_goal: [J1 (deg), J2 (deg), J3 (deg), J4 (deg), J5 (deg), J6 (deg)]` | _mandatory arg_    
Relative motion goal expressed in joint angles offset
- `velocity: int (mm/s)` | _mandatory arg_  
The speed at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending_perc: float (%)` | _optional kwarg, default = 0.0_  
The blending percentage for the motion

## Line motion
TOOD: Explanation of line motion

\
To move to an absolute point:
```Python
await conn.move_to_point_line(tcp_point_goal, speed, acceleration_duration, [blending, speed_is_velocity, blending_is_radius, use_precise_positioning])
```
- `tcp_point_goal: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Motion goal expressed in point and rotation
- `speed: float (%)` | _mandatory arg_  
The speed at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending: float (%)` | _optional kwarg, default = 0.0_  
The blending for the motion
- `speed_is_velocity: bool` | _optional kwarg, default = False_  
Describe the speed as a velocity. This changes the `speed` argument to `int (mm/s)`
- `blending_is_radius: bool` | _optional kwarg, default = False_  
Describe the blending as a radius. This changes the `blending` argument to `int (deg)`
- `use_precise_positioning: bool` | _optional kwarg, default = False_  
Use precise positioning. This will result in a more accurate pose, but can cause more stress to the joints

\
To move to a relative point offset:
```Python
await conn.move_to_relative_point_line(relative_point_goal, speed, acceleration_duration, [blending, relative_to_tcp, speed_is_velocity, blending_is_radius, use_precise_positioning])
```
- `relative_point_goal: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Relative motion goal expressed in point and rotation offset
- `speed: float (%)` | _mandatory arg_  
The speed at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `blending: float (%)` | _optional kwarg, default = 0.0_  
The blending for the motion
- `relative_to_tcp: bool` | _optional kwarg, default = False_  
Move relative to the TCP. If not enabled, the active base will be used
- `speed_is_velocity: bool` | _optional kwarg, default = False_  
Describe the speed as a velocity. This changes the `speed` argument to `int (mm/s)`
- `blending_is_radius: bool` | _optional kwarg, default = False_  
Describe the blending as a radius. This changes the `blending` argument to `int (deg)`
- `use_precise_positioning: bool` | _optional kwarg, default = False_  
Use precise positioning. This will result in a more accurate pose, but can cause more stress to the joints

## Circle motion
TOOD: Explanation of circle motion

\
To move on a circular path:
```Python
await conn.move_on_circle(tcp_point_1, tcp_point_2, speed, acceleration_duration, [arc_angle, blending_perc, speed_is_velocity, use_precise_positioning])
```
- `tcp_point_1: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Motion keypoint expressed in point and rotation
- `tcp_point_2: [X (mm), Y (mm), Z (mm), RX (deg), RY (deg), RZ (deg)]` | _mandatory arg_  
Motion keypoint expressed in point and rotation
- `speed: float (%)` | _mandatory arg_  
The speed at which the motion should maximally occur
- `acceleration_duration: int (ms)` | _mandatory arg_  
The duration for accelerating to the maximum speed
- `arc_angle: int (deg)` | _optional kwarg, default = 0_  
The arc angle on which the TCP will keep the same pose and move from current point to the assigned arc angle via the given point and end point. If this value is 0, the TCP will move from current point and pose to end point and pose via the point on arc with linear interpolation on pose
- `blending_perc: float (%)` | _optional kwarg, default = 0.0_  
The blending for the motion
- `speed_is_velocity: bool` | _optional kwarg, default = False_  
Describe the speed as a velocity. This changes the `speed` argument to `int (mm/s)`
- `use_precise_positioning: bool` | _optional kwarg, default = False_  
Use precise positioning. This will result in a more accurate pose, but can cause more stress to the joints