# Important Functions

---

### Server Functions

Functions located in server.js file

**socket.on('play video', function(data)** - Play or pause the current video client based on the current video status for all sockets connected to the room

**socket.on('play other', function(data)** - Plays current video client regardless of current status for all sockets connected to the room

---

### Sync Functions

Functions located in sync.js file

**socket.on('playVideoClient', function(data)** - Calls the play/pause function for the specific player

---

### Event Functions

Functions located in events.js file

**socket.on('justPlay', function(data)** - Plays the video client for the specific player