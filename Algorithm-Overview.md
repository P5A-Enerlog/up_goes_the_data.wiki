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