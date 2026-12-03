(motion_modes)=

# Motion modes

```{hint}
TL;DR: [MD x CANdle - motion modes](https://www.youtube.com/watch?v=XnD8sG22zro&t=0s)
```

There are several motion controllers that can be used on MD: 
| Mode | Inputs (targets) | Tuning parameters | Applications |
|------|--------|------------|--------------|
| Impedance Controller | position, velocity, torque (feedforward) | 2 | Legged robots, cobots, compliant mechanisms, force-feedback |
| Position PID (Cascade) | position | 8 | Robot arms, precision mechanisms |
| Velocity PID | velocity | 4 | Wheels, rovers, rotors, gyroscopes |
| Profile Position | position, velocity (cruise speed) | 4 + acceleration, deceleration | Robot arms, offline optimization, safety mechanisms |
| Profile Velocity | velocity | 4 + acceleration, deceleration | Offline optimization, precise velocity control, safety mechanisms |
| Raw Torque | torque | 0 | Custom controllers running on the host |

Targets that a mode does not use are ignored. For example, `targetVelocity` and `targetTorque` have no
effect in Position PID mode.

| Controller | Loop rate |
|------------|-----------|
| Impedance PD, Raw Torque | 40 kHz |
| Velocity PID, profile generators | 5 kHz |
| Position PID | 1 kHz |

To control the motor shaft with the user’s command MD is equipped with multiple control loops. The
position and velocity controllers are PID controllers with an anti-windup limit. The integrated error
(Σ error · dt) is clamped to ±`windup` before it is multiplied by kI, so the integral part of the
output is at most kI × `windup`. Without this limit the integrated error could grow to very large
values and overwhelm the P and D parts. The derivative is computed from the error.

```{figure} ./images/motion/motion_pid_structure.drawio.png
:alt: PID controller structure with the anti-windup limit on the integrated error
:class: bg-primary mb-1
:align: center
:class: no-scaled-link

PID controller structure
```

The controllers do not limit their own output. The torque command of every mode is clamped to
`maxTorque`, converted to current and clamped to `maxCurrent` before it reaches the current
controller. Velocity commands of the velocity and position modes are clamped to `maxVelocity`, and
`targetPosition` is clamped to the position limits when it is written. Clipped targets are reported
with the `WARNING_POSITION_CLIPPED`, `WARNING_VELOCITY_CLIPPED` and `WARNING_TORQUE_CLIPPED`
[motion warnings](status).

```{hint} 
<b>Selecting Controller & tuning advise</b>
While starting up with MD based actuators, when required system gains are not known, we highly advise
checking up Impendace PD mode.
This mode offers flexibility, simplicity and surprisingly good performance for wide variety of tasks. 
```

(impedance-pd)=
## Impedance PD

Impedance Control mode is a popular choice for mobile or legged robots, as well as for any compliant
mechanism (virtual spring, collaborative robots etc), force control and force feedback. The main idea behind it is to mimic the behavior of a torsional spring with variable
stiffness and damping. The parameters of the controller are:

- Position Target
- Velocity Target
- kP (position gain)
- kD (velocity gain)
- Torque Feed Forward (Torque FF)

The torque output is proportional to the position error and velocity error and additionally
supplemented with a torque command from the user (`targetTorque`, torque feedforward):

$$
\tau = \tau_{ff} + k_P \, (x_{target} - x) + k_D \, (v_{target} - v)
$$

The controller runs at 40 kHz. Its output is limited only by `maxTorque` (and `maxCurrent`). Here are some of the most common applications for
this control mode:

- <b>Raw torque controller</b> - when kP and kD are set to zero, the torque_ff command is equal to
  the output controller torque. The Raw Torque mode gives the same result without the gains.
- <b>Spring-damper mechanism</b> - when velocity target is set to 0, impedance controllers kP gain
  acts as the virtual spring stiffness and kD as its damping coefficient. Example use case: a
  variable suspension for a wheeled robot, where suspension stiffness can be regulated by kP,
  damping by kD, and height (clearance) by changing the target position;
- <b>Compliant trajectory follower</b> - when trajectory (set of positions and velocities, optionally
  torque too) is known one can command both requested position and velocity to the actuator, which will
  allow for following trajectory with small deviation, while still allowing for compliant behaviors.
  This can be used in compliant robotic arms, allowing easy gravity and dynamics compensation (through
  torque feed forward), and precise position tracing through position and velocity commands.
- <b>High-frequency torque controller</b>, where its targets and gains can act as stabilizing agents
  to the torque command. Example use case: In legged robots, force control can be achieved by
  advanced control algorithms, which usually operate at rates below 100 Hz. It is usually enough to
  stabilize the robot but too slow to avoid vibrations. Knowing desired robot's joint positions,
  velocities, and torques, drives can be set to produce the proper torque and hold the
  position/velocity with small gains. This would compensate for any high-frequency oscillations
  (vibrations) that may occur, as the impedance controller works at 40kHz (much faster than \<100
  Hz).
- <b>Idle</b> - when kP and kD are set to zero, and the torque_ff command is equal to zero, the
  motor shaft will be free to rotate. When the drive is disabled it connects all the windings
  together for safety. This mode can be useful for enabling free rotation of the shaft, but the
  rotational energy should not be too high as the voltages induced in the motor windings could break
  the driver.

The impedance controller is relatively simple and works according to the schematic below:

```{figure} ./images/motion/motion_impedance.drawio.png
:alt: Impedance controller structure
:class: bg-primary mb-1
:align: center
:class: no-scaled-link

Impedance controller structure
```

(velocity-pid)=

## Velocity PID

Velocity PID controller calculates velocity error based on target velocity (set by user) and
estimated velocity read from the encoder. Its output is a torque command for the internal
current/torque controller. The controller runs at 5 kHz. The target velocity is clamped to
`maxVelocity`. There is no torque feedforward in this mode. The parameters of the controller are:

- Velocity Target (in [rad/s])
- kP (proportional gain)
- kI (integral gain)
- kD (derivative gain)
- I windup (limit of the integrated error, see above)

```{figure} ./images/motion/motion_velocity_pid.drawio.png
:alt: Velocity PID controller structure
:class: bg-primary mb-1
:align: center
:class: no-scaled-link

Velocity PID controller structure
```

(position-pid)=

## Position PID (Cascade)

Position PID mode is the most common controller mode used in industrial servo applications. In MD,
it is implemented as a cascaded PID controller. This means that the controller is working in two
stages, firstly the position error is calculated, and it is then passed to the Position PID, which
outputs the velocity command. The velocity command is clamped to `maxVelocity` and passed as an input
to the Velocity PID controller, which outputs commanded torque. The Position PID runs at 1 kHz and the
Velocity PID at 5 kHz. `targetVelocity` and `targetTorque` are not used in this mode. This mode uses
both Position PID and Velocity PID and thus needs the following parameters:

For Position PID:

- Position Target (in [rad])
- kP (proportional gain)
- kI (integral gain)
- kD (derivative gain)
- I windup (limit of the integrated error)

For Velocity PID:

- kP (proportional gain)
- kI (integral gain)
- kD (derivative gain)
- I windup (limit of the integrated error)

To properly tune the controller, it is recommended to first tune the velocity controller (in
velocity PID mode), and then the position PID. The controller can be described with a diagram:

```{figure} ./images/motion/motion_position_pid.drawio.png
:alt: Position PID cascade controller structure
:class: bg-primary mb-1
:align: center
:class: no-scaled-link

Position PID (cascade) controller structure
```

## Velocity Profile

The velocity profile motion mode changes the velocity setpoint with constant acceleration and
deceleration. Every 5 kHz cycle the profile generator moves its velocity setpoint towards
`targetVelocity` (clamped to `maxVelocity`): by `profileAcceleration` when the speed increases, by
`profileDeceleration` when it decreases. The setpoint is the input of the Velocity PID.

```{figure} ./images/motion/motion_velocity_profile.drawio.png
:alt: Velocity profile generator structure
:class: bg-primary mb-1
:align: center
:class: no-scaled-link

Velocity profile structure
```

## Position Profile

The position profile motion mode moves to `targetPosition` with a trapezoidal velocity profile. It
does not use the Position PID. Every 5 kHz cycle the profile generator computes the velocity towards
the target, limited by:

- the cruise speed - `targetVelocity` (clamped to `maxVelocity`),
- the speed from which the drive can still stop at the target -
  $\sqrt{2 \cdot profileDeceleration \cdot |distance|}$.

This velocity is ramped with `profileAcceleration` / `profileDeceleration`, and passed to the
Velocity PID. `profileVelocity` (`0x120`) is an alias of `targetVelocity`.

```{figure} ./images/motion/motion_position_profile.drawio.png
:alt: Position profile generator structure
:class: bg-primary mb-1
:align: center
:class: no-scaled-link

Position profile structure
```

```{note}
Position Profile has no position integrator. Under a static load (for example gravity) the drive
can stop slightly short of the target. Use Position PID when the static position error matters.
```

```{note}
`maxAcceleration` (`0x114`) and `maxDeceleration` (`0x115`) are not applied by the profile modes. Set
the profile acceleration and deceleration directly.
```

## Controller implementation

Controller implementation can be useful for simulating the actuators in virtual environments. Please
find the PID and impedance C/C++ language implementations below. `dt` is 1/1000 s for the Position
PID and 1/5000 s for the Velocity PID. The feedforward argument is always 0 in the PID-based modes.

```
float PID_perform(PID *c, float target, float actValue, float feedForward)
{
	c->errorLast = c->error;
	c->error = target - actValue;
	c->integrator += c->error * c->dt;
	c->integrator = clamp(c->integrator, -c->windup, c->windup);
	c->de = (c->error - c->errorLast) / c->dt;
	return c->kp * c->error + c->ki * c->integrator + c->kd * c->de + feedForward;
}
```

```
float ImpedancePD_perform(ImpedancePD *c, float targetPosition, float targetVelocity,
                          float position, float velocity, float feedForward)
{
	return feedForward + c->kp * (targetPosition - position) + c->kd * (targetVelocity - velocity);
}
```

The output of every controller is then clamped to `maxTorque`:

```
torque = clamp(torque, -maxTorque, maxTorque);
```

(Motion_controller_tuning)=

## Motion controller tuning

```{hint}
The best way to get started with tuning is to copy the [default gains](https://2d033567-d193-42c8-9e42-4931131b206f.usrfiles.com/ugd/2d0335_4f52c3bdab9e4b1cbd2cec68e48b7e14.pdf) and tweak them. You can treat this section as our recommendation for tuning the controllers, but [online articles](https://www.motioncontroltips.com/how-are-servo-system-velocity-control-loops-tuned/) can be useful as well
```

The first step to correctly set up the gains is to start with our
[default gains](https://2d033567-d193-42c8-9e42-4931131b206f.usrfiles.com/ugd/2d0335_4f52c3bdab9e4b1cbd2cec68e48b7e14.pdf).
There are three sets of default gains that are set on each motor power up and thus they allow for
restoring the actuator to a default state in case some gains were set incorrectly by the user. These
gains are also a great starting point for user modifications when the actuator has to be used in a
specific application requiring high positioning accuracy or very dynamic movements.

```{note}
Default gains are set to work with CANdle examples. This way they can be assumed to be universal but it does not have to always be the case
```

```{hint}
When something does go wrong during the tuning process just power-cycle the actuator - the default gains will be restored.
```

```{warning}
Always keep your safety limits low when experimenting with gains. Gains not suitable for your system may cause oscillations and unstable operation of the MD-based actuators
```

### Velocity PID / Velocity Profile

1. Start by slowly increasing kp gain of the controller keeping ki kd and iWindup set to zero
1. increase set iWindup to 1.0 and try increasing ki to see if it helps to reach the setpoint
   velocity
1. Generally try to avoid using kd

### Position PID / Position Profile

Position Profile uses only the Velocity PID - tune it as described above and set the profile
acceleration and deceleration. For Position PID:

1. Tune the Velocity PID first - make sure in Velocity PID mode the actuator is able to follow the
   setpoints
1. Start by slowly increasing kp gain of the position controller keeping ki kd and iWindup set to
   zero
1. Increase set iWindup to 1.0 and try increasing ki to see if it helps to reach the setpoint
   velocity
1. Generally try to avoid using kd

### Impedance PD

1. Increase kp to the point you're satisfied with the stiffnes of the output shaft (the spring
   coefficient)
1. Increase kd to the point your satisfied with the damping of the output shaft (the damping
   coefficient)
1. Avoid setting kd too high - it may cause severe vibrations.

### Current PI / Torque bandwidth

Current/torque PI is the lowest-level controller. Its gains are not directly user-configurable,
however, they can be modified using the bandwidth parameter. Please see the calibration section for
more insight on the topic.

The torque bandwidth can be adjusted based on the dynamics of the actuator and application. The bandwidth
controls how 'aggressively' the current (thus torque) control is applied. This is a tradeoff between 
torque responsiveness, and factors like audible noise, position/velocity readout noise, high-frequency
vibrations etc. For most cases, like position/velocity control, the default setting of 100/500 Hz is 
usually sufficient. For very dynamic applications, for example for damping high-frequency vibrations 
(100+/1000+ hz) increasing the bandwidth may improve the performance.

