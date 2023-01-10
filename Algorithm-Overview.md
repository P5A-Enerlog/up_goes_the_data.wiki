## Time 
The user can chose a frequency to send data, minimum is every 5 min and maximum is once an hour, it is stored in the `TIME_INTERVAL` variable and takes values in minutes, between 5 and 59.  
More precisely, it will send data every time the current minutes are the `TIME_INTERVAL` value. For example, if it is set to 15, data will be sent at xx:00, xx:15, xx:30 and xx:45 where xx is any hour of the day. Whenever the system is turned on or restarted, it will respect this schedule.  

![times diagram](https://github.com/P5A-Enerlog/up_goes_the_data/tree/main/images/times.svg)

To do this, it will sync the time from an external API, [timeapi.io](https://timeapi.io) and parse it to return the current minutes.  

## Flowchart
```mermaid
flowchart TD
  A[import libraries]-->B[define pins]
  B-->C[init sensors]
  subgraph Setup
    C-->D[connect wifi]
  end
  D-->E{is it preparation time?}
  subgraph Loop
    E--yes-->F[disconnect wifi]
    F-->G[get DHTs values]
    G-->H[get thermocouples values]
    H-->I[set fan speed]
    I-->J[get pyranometer value]
    J-->K[get anemometer value]
    K-->L[connect wifi]
    L-->M[wait until next send time]
    M-->N[upload each sensor data]
    E--no-->O[wait 1 min]-->P[wait until 3 min before next send time]
    E---Q
  end
    N-->Q(end)
    P--------->Q
```