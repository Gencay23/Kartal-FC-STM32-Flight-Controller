# 🦅 KARTAL-FC: Tactical Autonomous Flight Controller & Precision Drop System

Hey there! 👋 Welcome to my avionics project. 

I built **KARTAL-FC** to dive deep into **STM32 microcontrollers, Sensor Fusion, and Autonomous Navigation**. The goal was simple but challenging: build a custom flight computer from scratch that can navigate to a specific GPS coordinate, calculate its bearing, and autonomously drop a payload (like a parachute or a care package) when it reaches a certain altitude.

No Ardupilot, no pre-written flight stacks. Just pure C code, mathematics, and STM32 HAL libraries.

## 🛠️ What's under the hood?

I used a modular approach with hardware interrupts to handle different tasks simultaneously without blocking the main processor loop:

* **MPU6050 (IMU):** Reads Accelerometer and Gyroscope data via I2C. I wrote a custom **Complementary Filter** to eliminate gyro drift and vibration noise to get stable Roll & Pitch angles.
* **NEO-6M (GPS):** The tricky part! I used **UART Interrupts** to parse incoming NMEA (`$GPGGA`) strings in the background. This ensures the main loop doesn't freeze while waiting for satellite data.
* **Navigation Engine:** Uses spherical trigonometry! 
  * Calculates the **Haversine Distance** (exact distance in meters accounting for Earth's curvature).
  * Calculates the **Target Bearing** (the compass angle the UAV needs to turn to reach the destination).
* **BMP280 (Barometer):** Calculates Above Ground Level (AGL) altitude by taking a ground-zero pressure reading on startup.
* **Hardware PWM:** Triggers a servo motor to release the payload.

## 🧠 The Mission Logic

The payload release isn't just time-based. It requires two critical spatial conditions to be met simultaneously for safety:
1. The aircraft must be **under 50 meters** of altitude.
2. The aircraft must be **within 10 meters** of the target GPS coordinate.

```c
// Trigger Condition inside the Main Loop
if (Relative_Altitude <= 50.0 && Distance_To_Target < 10.0) {
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, 2000); // Release the payload!
}






How to use this code
Clone this repo and open it in STM32CubeIDE.

Connect your sensors:

I2C1: MPU6050 and BMP280

USART3: NEO-6M GPS Module

TIM2 (CH1): Servo Motor

USART2: USB to PC for Telemetry

Go to main.c and change the target coordinates to your desired location:

C
float Target_Lat = 40.104046;  
float Target_Lon = 26.416867; 
Build, flash, and open a Serial Terminal (115200 baud) to watch the telemetry flow!

📝 Developer Notes & TODO List
Currently, the system knows the bearing to the target, but MPU6050 lacks a magnetometer to know where the UAV's nose is actually pointing (Heading/Yaw).

[ ] Calculate "Course Over Ground (COG)" using GPS history to estimate the current heading without a compass.

[ ] Upgrade the Complementary Filter to a Kalman Filter for better stability during high-vibration maneuvers.

[ ] Integrate an HMC5883L Magnetometer for absolute Yaw data.

[ ] Add an SD Card module to log flight data (Blackbox feature).

Built with passion for embedded avionics and defense technologies.