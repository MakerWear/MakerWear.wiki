## Action
Action modules contain components that perform some sort of physical action. All action modules take in 1 analog input, use that input to perform an action, and propagate the input signal unchanged to 3 analog outputs. 

|  Module   |  Description    |
| :--   |  :--   |
| ![image][square] <br> [SingleLight](https://github.com/MakerWear/MakerWear/blob/master/Common/Wiki/images/Action/SingleLightRed.png) <br> - ATtiny85 <br> - 1 x 3 <br> - 25mA  | Contains a single color LED that is lit with brightness corresponding to input voltage |
| ![image][square] <br> [MultiColorLight](../tree/master/Common/Wiki/images/MultiColorLight) <br> - ATtiny85 <br> - 1 x 3 <br> - 35mA  | Contains a multicolor (RGB) LED. Different input voltages correspond to different colors. As the voltage increases from 0 to 5V, colors are displayed in the following order: Blue, Cyan, Green, Orange, Red, Purple, White |

---

| Module | Details | Description |
| :--    |  :--    |  :--        |
| [SingleLight](../tree/master/Modules/Action/SingleLight) <br> ![image][square]| <ul><li> ATtiny85 </li> <li> 1 input 3 output </li> <li> draws 25mA </li> </ul> | Contains a single color LED that is lit with brightness corresponding to input voltage |
| [MultiColorLight](../tree/master/Modules/Action/MultiColorLight) <br> ![image][square]  | <ul><li> ATtiny85 </li> <li> 1 input 3 output </li> <li> draws 35mA </li> </ul> | Contains a multicolor (RGB) LED. Different input voltages correspond to different colors. As the voltage increases from 0 to 5V, colors are displayed in the following order: Blue, Cyan, Green, Orange, Red, Purple, White |

---
<table>
<tr>
<td><img src="https://github.com/myjeeed/MakerWear/blob/master/Common/Wiki/images/black_square.png"> <br> <a href="../tree/master/Modules/Action/SingleLight"> SingleLight </a> </td>
<td> <ul><li> ATtiny85 </li> <li> 1 input, 3 output </li> <li> draws 25mA </li> </ul> </td>
</tr> <tr> <td colspan="2"> Contains a single color LED that is lit with brightness corresponding to input voltage </td> </tr>
<tr>
<td><img src="https://github.com/myjeeed/MakerWear/blob/master/Common/Wiki/images/black_square.png"> <br> <a href="../tree/master/Modules/Action/MultiColorLight"> MultiColorLight </a> </td>
<td> <ul><li> ATtiny85 </li> <li> 1 input, 3 output </li> <li> draws 35mA </li> </ul> </td>
</tr> <tr> <td colspan="2"> Contains a multicolor (RGB) LED. Different input voltages correspond to different colors. As the voltage increases from 0 to 5V, colors are displayed in the following order: Blue, Cyan, Green, Orange, Red, Purple, White </td> </tr>
</table>


| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- |
| [SingleLight](../tree/master/Modules/Action/SingleLight) | Contains a single color LED that is lit with brightness corresponding to input voltage | 1 x Analog | 3 x Analog |
| [MultiColorLight](../tree/master/Modules/Action/MultiColorLight) | Contains a multicolor (RGB) LED. Different input voltages correspond to different colors. As the voltage increases from 0 to 5V, colors are displayed in the following order: Blue, Cyan, Green, Orange, Red, Purple, White | 1 x Analog | 3 x Analog |
| [LightBar](../tree/master/Modules/Action/LightBar) | Contains 4 LEDs. A higher input voltage causes more of the LEDs to be turned on | 1 x Analog | 3 x Analog |
| [SoundMaker](../tree/master/Modules/Action/SoundMaker) | Contains a speaker. Higher input voltages cause musical notes of higher pitches to be played. 7 different notes can be played | 1 x Analog | 3 x Analog |
| [Vibration](../tree/master/Modules/Action/Vibration) | Contains a vibration motor. Higher input voltages increases the intensity of vibration | 1 x Analog | 3 x Analog |
| [Spinner](../tree/master/Modules/Action/Spinner) | Contains a DC motor. Higher input voltages increases the speed of rotation | 1 x Analog | 3 x Analog |
| [Number](../tree/version-1.2/Modules/Action/Number) | Contains a 7-segment display. The input voltage is displayed on the display as a number in the range 0 - 9 | 1 x Analog | 3 x Analog |
| [Sender](../tree/version-1.2/Modules/Action/Sender) | Contains an IR LED. The input voltage is transmitted using IR codes that can be picked up by the [Receiver](../tree/master/Modules/Sensor/Receiver) module | 1 x Analog | 3 x Analog |
| [Rotator](../tree/master/Modules/Action/Rotator) | Contains a servo motor. The input voltage controls the angle of rotation of the motor | 1 x Analog | 3 x Analog |

---

### Sensor
Sensor modules contain components to detect physical behaviors and turn them into electronic signals. All sensor modules contain one analog input and three analog outputs. In most modules, the input value is used to scale the range of the sensor. When a sensor is detecting the highest value possible, its output will be equal to the input. The ColorDetector and TemperatureSensor use their input value differently, and are exceptions to this.

| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- |
| [MotionDetector](../tree/master/Modules/Sensor/MotionDetector) | Contains an accelerometer to detect motion. The output voltage is proportional to the intensity of motion detected. | 1 x Analog | 3 x Analog |
| [ColorDetector](../tree/master/Modules/Sensor/ColorDetector) | Contains a color sensor and a bright LED to assist sensing. **Note: This module does not use its input to scale the range of output values.** When the input voltage is close to HIGH the LED will turn on and the sensor will detect colors. When it is lower, the module will continually output the last value it detected. The output values for each color corresponds the input voltages for the MultiColorLight, so that the color detected can be displayed using the MultiColorLight module. | 1 x Analog | 3 x Analog |
| [DistanceSensor](../tree/master/Modules/Sensor/DistanceSensor) | Contains two IR LEDs and an IR receiver to detect distance. The output voltage is inversely proportional to the distance detected. (A smaller distance creates a larger output voltage) | 1x Analog | 3 x Analog |
| [TiltSensor](../tree/master/Modules/Sensor/TiltSensor) | Contains a tilt ball switch. When the switch is triggered, the output voltage is the same as the input voltage. Otherwise, the output is 0. | 1 x Analog | 3 x Analog |
| [ImpactSensor](../tree/master/Modules/Sensor/ImpactSensor) | Contains a vibration sensor (spring based) to detect impacts. The output voltage is proportional to the intensity of the impact. | 1 x Analog | 3 x Analog |
| [Button](../tree/master/Modules/Sensor/Button) | Contains a push button. When the button is pressed, the output voltage is the same as the input voltage. Otherwise, the output is 0.| 1 x Analog | 3 x Analog |
| [LightSensor](../tree/master/Modules/Sensor/LightSensor) | Contains a photoresistor to detect light. The output voltage is proportional to the intensity of the light detected| 1 x Analog | 3 x Analog |
| [SunLightDetector](../tree/master/Modules/Sensor/SunlightDetector) | Contains a UV light detecter to detect sunlight. The output voltage is proportional to the intensity of the sunlight detected | 1 x Analog | 3 x Analog |
| [TemperatureSensor](../tree/master/Modules/Sensor/TemperatureSensor) | Contains an IR temperature reader to detected temperature. **Note: This module does not use its input to scale the range of output values.** When the input value is close to 0, the module does nothing and outputs 0. For all other input values, it outputs a voltage corresponding to the current temperature. Output voltages are mapped to temperatures from 32°F to 150°F. | 1 x Analog | 3 x Analog |
| [Receiver](../tree/master/Modules/Sensor/Receiver) | Contains an IR receiver to read values transmitted from Sender module. **Note: This module does not use its input to scale the range of output values.** When the input value is close to 0, the module does nothing and outputs 0. For all other input values, it outputs a voltage corresponding to the value received from the sender. If it stops receiving data from the sender, it will continually output the last value received. | 1 x Analog | 3 x Analog |

---

### Modifier
Modifier modules take in the input signal and change it, outputting the resulting signal. Some have potentiometers on top to help determine the change. They all take 1 analog input and have 3 analog outputs.

| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- |
| [Threshold](../tree/version-1.2/Modules/Modifier/Threshold) | Outputs HIGH if input value is above a threshold, otherwise it will output LOW. Threshold determined by potentiometer on top. | 1 x Analog | 3 x Analog |
| [Inverter](../tree/version-1.2/Modules/Modifier/Inverter) | Outputs the inverse of the input. Inverse calculated by subtracting input from HIGH voltage level. | 1 x Analog | 3 x Analog |
| [Fade](../tree/version-1.2/Modules/Modifier/Inverter) | Outputs a fading signal after each rising edge. Duration of fade is determined by a potentiometer on top. | 1 x Analog | 3 x Analog |
| [VolumeKnob](../tree/version-1.2/Modules/Modifier/VolumeKnob) | Outputs a voltage between 0 and input value. Determined by potentiometer on top. | 1 x Analog | 3 x Analog |
| [SquareGenerator](../tree/version-1.2/Modules/Modifier/SquareGenerator) | Outputs a square wave that alternates between 0 and input value. Period of wave is determined by potentiometer on top. | 1 x Analog | 3 x Analog |
| [SineGenerator](../tree/version-1.2/Modules/Modifier/SineGenerator) | Outputs a sine wave that changes between 0 and input value. Period of wave is determined by potentiometer on top. | 1 x Analog | 3 x Analog |
| [Counter](../tree/version-1.2/Modules/Modifier/SineGenerator) | Output voltage increases by a set amount every time a falling edge is detected. There are 10 discreet output levels, after the tenth it goes back down to the first level.| 1 x Analog | 3 x Analog |

---

### Power
The power module tells subsequent modules that they can start performing their tasks.

| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- | :-- |
| [Power](../tree/version-1.2/Modules/Power) | Outputs a HIGH signal to all surrounding modules. | N/A | 6 x Analog |

---

### Other
These modules do not fit into any of the categories above.

| Module | Description | Input Type | Output Type |
| :-- | :-- | :-- | :-- |
| [DIY](../tree/master/Modules/Other/Wire) | Has small breadboard on top to allow different sensors and actuators to be attached. Pins for Power, Ground, Input, and Output are provided. | 1 x Analog | 3 x Analog |
| [Wire](../tree/version-1.2/Modules/Other/Wire) | Composed of two modules; one modules sends input and ground along a wire to another module. Allows for different sockets to be connected. | 1 x Analog | 3 x Analog |
| [Dummy](../tree/version-1.2/Modules/Other/Dummy) | Passes on the signal by directly connecting outputs to input. | 1 x Analog | 3 x Analog |

[square]: https://github.com/myjeeed/MakerWear/blob/master/Common/Wiki/images/black_square.png