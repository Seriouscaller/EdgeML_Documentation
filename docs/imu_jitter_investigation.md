#### Workshop 5 Task
Fredrik had a theory that the jittery imu behaviour last workshop could be resolved by upgrading the firmware. Before we installed the latest firmware (2026-10) we answered a few questions below.

| Measurement | Drone D10 |
| :--- | :--- |
| Stable or unstable (from instructor) | Unstable |
| A Firmware version | 2026.08 |
| B Self test passed? | yes |
| C Decks detected | 2 decks found: bcLighthouse4 for deck 0; bcLedRing for deck 1 |
| D Battery (V) | Idle 4.22V; SAG 0.52 (<0.70) |
| E Gyro at rest, max (deg/s) | Attitude rate: gyro x,y,z 0.5 |
| F Roll / pitch at rest (deg) | Pitch: Slowly decreasing from 0 into negative; Roll: Slowly decreasing from 0 into negative|
| G Base stations: received / geometry / calibration | N/A |
| H Drift at rest after reset (cm) | Drift increasing. |
| I Moved +1 m: X and Y correct? | When moved 1 m the y-value increased as expected. |
| J Propellers OK and same as stable drone? | OK |
| K Motors spin smoothly? | OK |
| L Battery cable clear of all propellers? Other mechanics | Yes |
| M Propeller test: which motors spin? HEALTH: result | Variance M1-M4; M4 much higher variance 35.24 (M4 = front left motor.) |

##### Suspected old firmware:
![Suspected old firmware 2026.08.rc2](../images/firmware_1.png)

##### Drone log
Console log after starting up drone. Before any firmware update.
Possible Kalman filter problem.
```log
SYS: ----------------------------
SYS: Crazyflie 2.1 is up and running!
SYS: Build 0:54f31e243a0b (2026.08) CLEAN
SYS: I am 0x383134373135511000420025 and I have 1024KB of flash!
CFGBLK: v1, verification [OK]
DECK_DISCOVERY: Backend found: onewire
DECK_DISCOVERY: Backend found: deckctrl
DECK_CORE: 2 deck(s) found
DECK_CORE: Calling INIT on driver bcLighthouse4 for deck 0
DECK_CORE: Calling INIT on driver bcLedRing for deck 1
IMU: BMI088: Using I2C interface.
IMU: BMI088 Gyro connection [OK].
IMU: BMI088 Accel connection [OK]
IMU: BMP388 I2C connection [OK]
ESTKALMAN: Attitude reversion deactivated by deck
ESTIMATOR: Using Kalman (2) estimator
CONTROLLER: Using PID (1) controller
MTR-DRV: Using brushed motor driver: PWM
SYS: About to run tests in system.c.
SYS: NRF51 version: 2026.08 (CF21)
EEPROM: I2C connection [OK].
STORAGE: Storage check [OK].
IMU: BMI088 gyro self-test [OK]
SYS: Self test passed!
STAB: Wait for sensor calibration...
SYS: Free heap: 15792 bytes
LHFL: Lighthouse bootloader version: 2
STAB: Starting stabilizer loop
ESTKALMAN: State out of bounds, resetting
ESTKALMAN: Attitude reversion deactivated by deck
LHFL: Bitstream CRC32: 563A0D3E [PASS]
LHFL: Firmware version 7 verified, booting deck!
ESTKALMAN: State out of bounds, resetting
ESTKALMAN: Attitude reversion deactivated by deck
ESTKALMAN: State out of bounds, resetting
ESTKALMAN: Attitude reversion deactivated by deck
ESTKALMAN: State out of bounds, resetting
ESTKALMAN: Attitude reversion deactivated by deck
ESTKALMAN: State out of bounds, resetting
ESTKALMAN: Attitude reversion deactivated by deck
ESTKALMAN: State out of bounds, resetting
ESTKALMAN: Attitude reversion deactivated by deck
ESTKALMAN: State out of bounds, resetting
ESTKALMAN: Attitude reversion deactivated by deck
ESTKALMAN: State out of bounds, resetting
ESTKALMAN: Attitude reversion deactivated by deck
```

##### Debug information 
Found in CFClient under help/debug

```log
Cfclient
Cfclient version: 2026.8.1
System: win32
Python: 3.14.6
Qt: 6.7.1
PyQt: 6.7.1

Interface status
radio: Crazyradio version 5.4
UsbCdc: No information available
udp: No information available
prrt: No information available
cpx: None

Input readers
PySDL2 (0 devices connected)

Input devices
None

Crazyflie
Connected: radio://0/10/2M
Firmware: 54f31e243a0b (CLEAN)

Decks found
bcLighthouse4: rev=D, adr=0D225F6201000026
bcLedRing: rev=B, adr=0DEDE45D01000070

Sensors found
BMP3XX: 1
imuPhi: 0.0
imuTheta: 0.0
imuPsi: 0.0
AK8963: 0
LPS25H: 0

Sensors tests
MPU6500: 0
AK8963: 0
LPS25H: 0
imuPhi: 0.0
imuTheta: 0.0
imuPsi: 0.0
```

##### Results after propeller-test:
```log
HEALTH: Acc noise floor variance X+Y:0.008736, (Z:0.024406)
HEALTH: Motor M1 variance X+Y: 1.51 (Z:7.12), voltage sag:0.38
HEALTH: Motor M2 variance X+Y: 3.58 (Z:3.61), voltage sag:0.39
HEALTH: Motor M3 variance X+Y: 9.79 (Z:2.85), voltage sag:0.38
HEALTH: Motor M4 variance X+Y: 35.24 (Z:75.14), voltage sag:0.39
HEALTH: Propeller test on M1. No threshold set. measured: 1.51
HEALTH: Propeller test on M2. No threshold set. measured: 3.58
HEALTH: Propeller test on M3. No threshold set. measured: 9.79
HEALTH: Propeller test on M4. No threshold set. measured: 35.24
```
Note: Motor M4 (Front left) has significant higher variance in both X+Y and Z.

##### Lighthouse
Troubleshooting the lighthouse beacons, we found that using lighthouse beacon 1 and 2 provided a stable droneposition, without it jumping around in cfclient. Test-flight using the two LH was also successful.

Possible defect LH beacons #3 and/or #4.