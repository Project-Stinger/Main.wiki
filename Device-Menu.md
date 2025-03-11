[[/images/device.jpg]]

<details>
<summary>Boot Screen (previously called "Name and Owner")</summary>
Change the name of the blaster, as well as owner contact and name. This info is displayed during boot. In case you lose the blaster, someone may be able to contact you through the provided phone number or email address and you have a chance of getting your blaster back. V2 also allows you to change the startup melody.
[[/images/boot-screen.jpg]]
</details>
<details>
<summary>Safety</summary>
Includes some optional safety features like disabling the SAFE screen after boot.
[[/images/safety.jpg]]

-   **SAFE after boot:** If enabled, requires you to unlock your blaster with a swipe gesture after booting to prevent accidental firing.
-   **V2 only - Fall Detection:** If enabled, the blaster will try to detect falls and disable itself until you unlock it again. It will block firing, and it will stop the motors idling to prevent damage and accidental firing.
-   **V2 only - Max Fire Angle:** You can set a maximum angle at which the blaster will fire. E.g. with 50° you can still shoot diagonally, but once you point the blaster more than 50° up or down, it will not fire.
-   **Allow higher RPM:** Strongly discouraged. Enables you to push the Target RPM up to 80000. According to internal testing, this does not lead to any improvement in dart speed, and only increases wear on the darts and motors. Flywheels can explode! This setting was previously located under Motors > Expert.
-   **Stall Detection:** Motors will stop spinning if one or more motors cannot start up, e.g. during a jammed dart. To reenable the motors, bring them into a state where they are supposed to be stopped (e.g. menu or a profile without idling) and then start them again.
</details>

<details>
<summary>Hardware Setup</summary>
[[/images/hardware-setup.jpg]]

-   **Joystick Calibration:** If you feel like the joystick is not read properly, you can do a calibration. Can also be started by holding the trigger for 5s during bootup.
-   **Flywheel tester:** Lets you spin each flywheel individually to check balance, functionality and direction.
-   **Remap motors:** After a disassembly, you need to make sure that the motors are mapped properly. Otherwise the dart may be accelerated incorrectly. Follow the instructions after starting the procedure for correct mapping.
-   **ESC Config:** You can configure settings of the internal ESC through a software called [BLHeliSuite32](https://github.com/bitdump/BLHeli/releases). To be able to connect from this software, start this mode. If you want to exit ESC Config, click disconnect in the BLHeliSuite32, press the trigger for 3s or cycle power from the battery.
-   **Magazine Detection:** Lets you calibrate the magazine detector (time-of-flight). If you have a magazine that is not detected properly, you can adjust the time-of-flight distances here.
-   **Input Diagnostics:** Shows the current values of all the sensors and other inputs. Useful for debugging if you think a sensor is broken, or if you are just a nerd interested in some internals.

</details>

-   **Documentation:** Link to this wiki.
-   **Firmware Info:** See info on the firmware of the blaster: Version, build date and git hash. You can also update the firmware here.
-   **Factory Reset:** Reset the blaster to factory defaults. All settings will be wiped. After a factory reset, you will be guided through a setup process with joystick calibration, motor remapping and some general settings.
