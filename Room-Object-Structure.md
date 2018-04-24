### Room Object Structure

io.sockets.adapter.rooms['room-'+roomnum]

This is the special object generated for every room created. Here is it's structure:

```
io.sockets.adapter.rooms['room-'+roomnum]
│   .host
|   .hostName
|   .users
│   .currPlayer
|   .length
│
└───.currVideo
│   |   .yt
│   |   .dm
│   |   .vimeo
|
└───.prevVideo
│   │
│   └───.yt
│   |   |   .id
│   |   |   .time
│   └───.dm
│   |   |   .id
│   |   |   .time
│   └───.vimeo
│       │   .id
│       │   .time
|
└───.queue
│   |   .yt
│   |   .dm
│   |   .vimeo
|
└───.sockets
    │   SOCKET-ID1
    │   SOCKET-ID2
    |   ...
```