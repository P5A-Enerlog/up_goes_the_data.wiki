# Wifi handling
## Intro
Arduino has built in libraries for wifi and other network functions and we have grouped all the related code to internet in the same custom library: [`client.h`](https://github.com/P5A-Enerlog/up_goes_the_data/blob/main/app/client.h).

## Wifi start
This method is used for connecting to the network and automatically reconnect:
```mermaid
graph TD
    A[Wifi Begin] --> C{Is connected?}
    C -->|Yes| E[End]
    C -->|No| D{Has it been\n >6 min}
    D -->|Yes| F{Has it been\n >8 min}
    D -->|No|C
    F -->|No|G[Restart Connection]
    F -->|Yes|H[Restart ESP]
```