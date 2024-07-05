![1719780980703](https://github.com/bastian2001/Stinger-Docs/assets/120202504/462afcd2-290e-40a1-9aca-2311246a1df4)

-   **Cell Count:** Number of cells in series in the battery pack. Auto 4/6S automatically selects the best fitting cell count, either 4S or 6S, dependent on the battery voltage during boot. Note that it is not recommended to use the blaster with a battery other than 6S, because it was designed and tuned for 6S.
-   **Warning voltage:** Voltage at which the blaster will start to warn you that the battery is low (per cell). This is not a hard cut-off, but a warning that you should stop using the blaster soon. The warning will be displayed by showing the battery voltage on the home screen in yellow.
-   **Shutdown Voltage:** Voltage at which the blaster will stop spinning temporarily.
-   **Storage Mode:** Spin the motors down to storage voltage. LiPos do not like to be stored fully nor empty. If your battery is above 3.8V per cell, this mode spins the motors slowly to discharge the battery to a safe storage voltage.

> [!NOTE]
> The blaster will completely and forcibly disable itself below 3.4V per cell to prevent damage to the battery. The blaster will not re-enable itself until the battery is disconnected and reconnected. This is a critical safety feature and is therefore not adjustable.
