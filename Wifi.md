# Wifi handling
## Intro
Arduino has built in libraries for wifi and other network functions and we have grouped all the related code to internet in the same custom library: [`client.h`](https://github.com/P5A-Enerlog/up_goes_the_data/blob/main/app/client.h).

## Wifi start
This method is used for connecting to the network and automatically reconnect:
```mermaid
graph TD
    A[Wifi Begin] --> C{Is connected?}
    C -->|Yes| E[End]
    C-->|No| D[wait 0.5 s]
    D --> F{Has it been\n 2 min?}
    F -->|Yes| G{Has it been\n >8 min?}
    F -->|No|C
    G -->|No|H[Restart Connection]
    H-->C
    G -->|Yes|I[Restart ESP]
```