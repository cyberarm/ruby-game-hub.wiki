# Ruby Game Hub
## Network Protocol (TCP)
All messages are encrypted using public/private key encryption.
### Connect:
* Client sends: `{method: :connect, time_sent: Time.now, username: "string", password: "password"}`
* Server sends: `{method: :identity, uuid: "n21gi2…" your_ping: Time, time_sent: Time.now}`

### Heart Beat:
* Client sends: `{method: :heart_beat, uuid: "n21gi2..."}`
* Server sends: `{method: :heart_beat, status: "confirmed"}`
* If client doesn't send heart beat for 30 seconds, they are removed from matchmaking.

### Disconnect:
* Client sends: `{method: :disconnect, uuid: "n21gi2…"}`
* Server sends: `{method: disconnect, status: "confirmed"}`

### Host Game:
* Client sends: `{method: :host_game, uuid: "n21gi2…"}`
* Server sends: `{method: :game, game: "game_uuid", host: "player_uuid"}`

### Join Game:
* Client sends: `{method: :join_game, uuid: "n21gi2…"}`
* Server sends (if game available): `{method: :game, game: "game_uuid", host: "player_uuid"}`
* Server removes player from matchmaking queue.
* Server sends (if game unavailable): `hosting: :game, game: :no_game}`

### Leave Game:
* Client sends: `{method: :leave_game, game: "game_uuid", player: "player_uuid"}`
* Server sends: `{method: :game, status: :left, uuid: "n21gi2…"}`
* Server adds player to matchmaking queue.

### Start Game:
* Server sends: `{method: :start_game, host: "player_username/id", ip_address: "192.167.21.123", port: 13462}`
* Client sends: `{method: :started_game, uuid: "n21gi2…"}`

### Leaderboards:
pending documentation.

### Game Invites:
pending documentation.

### Friends:
pending documentation.

### Chat:
in consideration.

### Terms explained:
1. method - what client is requesting.
2. time_sent - used to calculate ping.
3. username - users’ username.
4. password - user password.
5. uuid - clients temporarily "Api key"
6. your_ping - What the server thinks your ping is.
7. time_sent - client compares your_ping and time_sent, client can send {method: :ping_mismatch, uuid: "n21gi2…"} if ping is incorrect (25-45 milliseconds off).
8. game - Game object uuid, game you’re in.
9. host - Player object uuid, player who is hosting.
10. ip_address - address of player or server that is hosting.