# Configuration and Calibration

(calibration)=

## Calibration

```{danger}
**Calibration under wrong conditions can permanently damage the driver.** Run it only when setting up
a custom actuator for the first time.

**All MAB actuators come factory-calibrated.** Do not recalibrate them unless MAB Robotics technical
support advises you to.
```

Calibration should be performed when the MD controller is first mounted to the motor or when
anything changes in the motor-controller assembly. It has three main stages during which specific
parameters of the setup are measured and saved.

```{note}
The calibration has to be performed on a motor that is free to rotate with no load attached to its output shaft. If the calibration fails, you will see errors when executing the [`candletool md info`](candletool_commands) command. If the failure is critical the MD will remain disabled until the next calibration attempt.
```

### Pole pairs detection

In the first stage the motor will execute one full rotor revolution in order to check if the pole
pair count is correctly configured. If the detected number of pole pairs is not consistent with the
number that was typed in the \*.cfg file during motor setup the calibration will fail and an error
ERROR_POLE_PAIR_DET will be shown until the next calibration attempt. If you are unsure about the
number of pole pairs (you can check it by counting magnets and dividing it by 2) just place zero in
the \*.cfg file. Then the pole pairs will be automatically detected.

```{note}
In some rare cases, when pole pairs are correctly specified in the config, MD may not be able to verify
that correctly. In this case, refer to [FAQ](faq-calibration-failed), for a quick workaround.
```

### Encoder eccentricity

Encoder eccentricity is the second measurement that takes place. During this part, the motor
performs a slow single rotation in both directions to assess the amount of error due to non-axial
encoder placement and external magnetic disturbances.

### Motor resistance and inductance

Motor parameters - resistance and inductance are measured in order to calculate the correct current
PI controller gains to achieve a certain torque bandwidth (please see the section below). Both are
per-phase values. Resistance is measured from the current change between two DC voltage levels.
Inductance is measured by applying sine waves at two frequencies and comparing the motor impedance.

If you set resistance or inductance by hand, use per-phase values. A value of 0 means it is measured
during calibration.

```{note}
From firmware v3.0.3 resistance and inductance are measured per phase. Values measured by older
firmware are not directly comparable. Recalibrate the motor after updating to get consistent values.
```

### Torque bandwidth

Even though the torque command on MD controllers seems to be applied instantaneously, in reality,
it’s not the case. As in every system, there’s a response to the command which depends on the system
itself and the controller gains. A parameter called bandwidth was introduced to describe how fast
the output of a system reacts to the changing input. Calibrating the motor for a certain torque
bandwidth requires measuring motor parameters. This happens in the last calibration stage and
manifests as an audible sound (beep). The torque bandwidth default setting is set using the motor
config file. It can be set to anywhere from 50 Hz to 2.5 kHz, however it is important to note that
higher torque bandwidth causes a higher audible noise level. Please see the
[`candletool md calibration`](candletool_commands) command for more details on calibrating the
actuators. When the system that you’re designing is a highly dynamic one, you want the torque
bandwidth to be higher than the default setting of 50 Hz. Start by calibrating the drives for 1 kHz
torque bandwidth, and if you see this is still not enough you can increase it further.

(torque_bandwidth_change)=

#### Changing the torque bandwidth without full calibration

The current controller gains cannot be set directly. They are always computed from the motor
resistance, inductance and torque bandwidth. To change them without running the full calibration:

1. Write `motorResistance` (`0x01B`), `motorInductance` (`0x01C`) and/or `motorTorqueBandwidth`
   (`0x018`). This only changes the values in memory - the current controller gains stay the same.
2. Write `1` to `runCalibratePiGains` (`0x085`). The drive computes new current controller gains from
   the values in memory and applies them. The next time the motor is enabled it uses the new gains.
   They are **not saved** - after a power cycle the drive returns to the saved gains, which is useful
   for testing.
3. Write `1` to `runSaveCmd` (`0x080`) to save the new values and gains to non-volatile memory, so they
   are used after a power cycle.

On the CANopen firmware, step 2 is [0x2023:6 Calibrate Current PI Gains](canopen_setup).

(aux_encoder_calibration)=

### Output Encoder Calibration

The output encoder calibration routine is used to recognize the correct direction of rotation, and
record the correction lookup-table to account for non-axial placement of the encoder in respect to
the magnet.

```{warning}
The full calibration routine rotates the actuators output shaft by more than one single rotation in the FULL calibration mode. Please make sure the shaft is free to rotate during the test.
```

In case your setup is not able to complete a full rotation due to mechanical constraints you can set
the `output encoder calibration mode` to `DIRONLY` in your \*.cfg file in the [output encoder]
section. This way the calibration will end on the first stage - checking the correct direction of
rotation, so only 1/4 of a full rotation is needed. Please note that this is not possible using
off-axis encoder - it requires a full calibration routine.

In FULL mode center-mounted output encoders are measured while rotating in both directions (from
firmware v3.0.3), off-axis encoders in one direction only.

```{figure} images/Calibration/output_calibration_requirements.png
:class: bg-primary mb-1
:align: center
:class: no-scaled-link
```

To run the routine, use the [`candletool md calibration -e aux`](candletool_commands) command. after
completing the routine the MD will reboot and after that it is recommended to run the `candletool md info`
command in order to make sure the setup reports no errors:

```{figure} images/Calibration/mdtool_setup_info_allok.png

:alt: candle
:class: bg-primary mb-1
:align: center
:class: no-scaled-link
```

The output encoder parameters are rather straightforward, except the “output encoder last check”
errors. These values are filled during the output encoder check routine, which can be run using
[`candletool md test encoder aux`](candletool_commands). These params represent the output
encoder errors (max, min and standard deviation) with respect to the main encoder mounted on the
PCB. This means that if there are large inaccuracies during the calibration, or the output encoder
moves in your setup, you can always check how accurate it is by running the check_aux routine.

Example errors for ME_AS_CENTER:

```{figure} images/Calibration/errors_encoder_center.png
:alt: candle
:class: bg-primary mb-1
:align: center
:class: no-scaled-link
```

Example errors for ME_AS_OFFAXIS:

```{figure} images/Calibration/errors_encoder_offaxis.png
:alt: candle
:class: bg-primary mb-1
:align: center
:class: no-scaled-link
```

As can be seen, the non-axial encoder features larger errors, and thus can be utilized only for
initial position determination rather than output shaft control. In case the errors get too large
they will turn yellow after running [`candletool md test encoder aux`](candletool_commands)
command indicating there might be a problem with your setup:

```{figure} images/Calibration/errors_yellow.png
:alt: candle
:class: bg-primary mb-1
:align: center
:class: no-scaled-link
```

```{note}
These errors will limit the maximum gear ratio that can be used to unambiguously determine the startup output shaft position. Be sure to keep them as low as possible in your setup.
```

(config)=

## Config

MD's config allows for configuring the controller for a specific motor and the application it is
used in. This section will cover the parameters that are used in config files.

### [motor] section

| Name | Type | Min | Max | Description | Required |
|------|------|------|------|------|------|
| name | string | - | - | actuator name. Max 20 characters | no |
| pole pairs | u32 | 1 | 500 | the number of rotor magnets divided by 2. If you are unsure type zero here - during calibration it will be autodetected. Later on it is advised to retype it after the calibration to the config file. It can be accessed using candletool md info or by register access. | yes |
| torque constant | float | 0.0000001 | 500.0 | motor torque constant in Nm/A | yes |
| torque constant a | float | 0.0 | 1.0 | motor torque constant for phase A in Nm/A  | no |
| torque constant b | float | 0.0 | 1.0 | motor torque constant for phase B in Nm/A  | no |
| torque constant c | float | 0.0 | 1.0 | motor torque constant for phase C in Nm/A  | no |
| max current | float | 0.2 | 82.0 | maximum allowable phase (not power supply) current | yes |
| gear ratio | float | 0.001 | 1000 | gear ratio -> example 6:1 reductor is 0.166666 whereas 1:2 multiplicator is 2 | yes |
| torque bandwidth | unsigned | 50 | 2000 | torque bandwidth setting in Hz | yes |
| dynamic friction | float | 0.0 | 10000.0 | dynamic friction | no |
| static friction | float | 0.0 | 10000.0 | static friction | no |
| KV | unsigned | 0 | 10000 | declared KV of the motor - it is used when torque constant is set to zero. | no |
| calibration mode | enum | - | - | FULL, NOPPDET | no | 
| shutdown temp | unsigned | 25 | 127 | temperature threshold in \[*C\] of the motor that will cause a overtemperature stop. Note: this safety limit works only with a motor thermistor connected. If motor temp is 0*C when candletool md info is called, the thermistor is not populated or is not working. | no |


### [output encoder] section

For more information please refer to [aux encoder](aux_encoders) section.

| Name | Type | Values | Required |
|------|------|------|------|
| output encoder | enum | NONE, ME_AS_CENTER, ME_AS_OFFAXIS, RLS_17B_RS422, CM_OFFAXIS, M24B_CENTER, M24B_OFFAXIS, ONBOARD, RLS_17B_SPI, RLS_ORBIS_RS422, CE300 | no |
| output encoder default baud | unsigned | 9600-1000000 | no |
| output encoder mode | enum | NONE, STARTUP, MOTION, REPORT, CALIBRATED_REPORT, DUAL | no |
| output encoder calibration mode | enum | FULL, DIRONLY | no |
| dual encoder main teeth | unsigned | teeth on the main encoder gear, DUAL mode only (firmware v3.0.3+). 0 or missing keeps the drive value | no |
| dual encoder aux teeth | unsigned | teeth on the aux encoder gear, DUAL mode only (firmware v3.0.3+). 0 or missing keeps the drive value | no |

`MB053SFA17BENT00` is a deprecated name of `RLS_17B_RS422` and is still accepted. See
[Drives with DUAL encoders](dual_encoders) for the teeth count rules.


### [position PID] section

Position PID default gains (used at every startup, then can be modified using the C++/Python script,
or register access)

| Name | Type | Min | Max | Description | Required |
|------|------|------|------|------|------|
| kp | float | 0.0 | 100000.0 | proportional gain | yes |
| ki | float | 0.0 | 100000.0 | integral gain | yes |
| kd | float | 0.0 | 100000.0 | derivative gain | yes |
| windup | float | 0.0 | 100000.0 | integral limit | yes |


### [velocity PID] section

Velocity PID default gains (used at every startup, then can be modified using the C++/Python script,
or register access)

| Name | Type | Min | Max | Description | Required |
|------|------|------|------|------|------|
| kp | float | 0.0 | 100000.0 | proportional gain | yes |
| ki | float | 0.0 | 100000.0 | integral gain | yes |
| kd | float | 0.0 | 100000.0 | derivative gain | yes |
| windup | float | 0.0 | 100000.0 | integral limit | yes |


### [impedance PD] section

Impedance PID default gains (used at every startup, then can be modified using the C++/Python
script, or register access)

| Name | Type | Min | Max | Description | Required |
|------|------|------|------|------|------|
| kp | float | 0.0 | 100000.0 | proportional gain | yes |
| kd | float | 0.0 | 100000.0 | derivative gain | yes |


### [limits] section

Global limits used to issue warnings or errors.

| Name | Type | Min | Max | Description | Required |
|------|------|------|------|------|------|
| max position | float | -10000.0 | 10000.0| maximum position limit in rad | yes |
| min position | float | -10000.0 | 10000.0 | minimum position limit in rad | yes |
| max torque | float | 0.1 | 1000.0 | maximum allowed torque in Nm | yes |
| max velocity | float | 0.0001 | 1500.0 | maximum allowed velocity in rad/s | yes |
| max acceleration | float | 0.0001 | 10000.0 | max acceleration in rad/s^2 | yes |
| max deceleration | float | 0.0001 | 10000.0 | max deceleration in rad/s^2 | yes |


### [profile] section

These settings are respected in POSITION PROFILE and VELOCITY PROFILE modes.

| Name | Type | Min | Max | Description | Required |
|------|------|------|------|------|------|
| velocity | float | 0.0001 | 10000.0 | profile velocity in rad/s | yes |
| acceleration | float | 0.0001 | 10000.0 | profile acceleration in rad/s^2 | yes |
| deceleration | float | 0.0001 | 10000.0| profile deceleration in rad/s^2 | yes |
| quick stop deceleration | float | 0.0001 | 10000.0 | quick stop deceleration in rad/s^2 | no |


### [gpio] section

| Name | Type | Values | Description | Required |
|------|------|------|------|------|
| mode | enum | OFF, AUTO_BRAKE, GPIO_INPUT | gpio mode | no |


### [hardware] section

| Name | Type | Min | Max | Description | Required |
|------|------|------|------|------|------|
| shunt resistance | float | 0.0002 | 0.01 | phase current shunt resistance | no |
