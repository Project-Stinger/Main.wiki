
![1719780225376](https://github.com/bastian2001/Stinger-Docs/assets/120202504/08e9d0a8-3e8d-4bb3-b0ac-18fbc6623163)

- **Fire Mode:** The mode in which the pusher operates. 
	- Single: The pusher will only push one dart per trigger pull.
	- Burst: The pusher will push a set number of darts per trigger pull.
	- Continuous: The pusher will push darts as long as the trigger is pulled.
- **Burst Count** (only in Burst mode): The number of darts the pusher will push per trigger pull
- **Push Duration:** Duration in ms the pusher is active (extended) for each dart. Too short values can lead to unreliable feeding (especially if the battery is close to empty). Too long values can heat up the solenoid unnecessarily.
- **Retract Duration** (only burst and continuous): Duration in ms the pusher is inactive (retracted) after each dart. If set too short, the pusher may not have enough time to retract fully, leading to jams or missing a dart because the pusher is still extended or the mag is not fast enough. Longer values can be used to fire at a lower rate.