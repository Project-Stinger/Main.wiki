![image](https://github.com/bastian2001/Stinger-Docs/assets/120202504/e3ec628e-ecab-4dcc-85ae-ce5283f13ab1)

-   **Fire Mode:** The mode in which the pusher operates.
    -   Single: The pusher will only push one dart per trigger pull.
    -   Burst: The pusher will push a set number of darts per trigger pull.
    -   Continuous: The pusher will push darts as long as the trigger is pulled.
-   **Darts/s** (only in burst and continuous): Number of darts to fire per second in continuous or burst mode
-   **Burst Count** (only in Burst mode): The number of darts the pusher will push per trigger pull

<details>

<summary>Expert</summary>
![image](https://github.com/bastian2001/Stinger-Docs/assets/120202504/b6828639-9aff-4506-b717-8114e60727b4)


-   **Min. Push ms:** Duration in ms the pusher is active (extended) for each dart. Too short values can lead to unreliable feeding (especially if the battery is close to empty). Too long values can heat up the solenoid unnecessarily. Increase this value when you use a 4S battery or any other less than 6S.
-   **Min. Retract ms:** Duration in ms the pusher is inactive (retracted) after each dart. If set too short, the pusher may not have enough time to retract fully, leading to jams or missing a dart because the pusher is still extended or the mag is not fast enough. Longer values can be used to fire at a lower rate. Only relevant in Burst and Continuous mode.
-   **Pusher Decay ms:** Duration in ms, after which a new trigger will not fire another dart. This is useful to prevent double shots when you accidentally hit the trigger twice in quick succession.
</details>
