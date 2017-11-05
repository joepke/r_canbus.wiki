## Calculated distance vs. geometric distance

Comparison of methods to determine travelled distance:
- geometric distance between subsequent gps-positions
- multiplying measured speed (signalid = 191) and time gaps between speed signals (dt)

In some circumstances, methods yield similar results. In other cases, results differ greatly (differences > 200 m).
Possible causes: 
- average speed used in calculation not representative for the interval (speed measurement is missing ?)
- gps position inaccurate

Need to investigate the timing of position updates

## Braking events

Braking events can be identified as the time between brake-on and brake-off signals. In most cases, measured car speed drops within these intervals. In some cases, such a drop is not found, for instance when:
- speed change is less than 5 km/h, in which case no new speed recording is triggered
- a brake signal is missing (~5% of cases)

By combining the calculated speed loss and braking time, a separation can be made between 'sudden brake stops' and 'lightly touching the pedal'. 


