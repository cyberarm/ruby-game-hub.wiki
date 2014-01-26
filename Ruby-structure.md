## Ruby structure
### Game:
* UUID
* mode
* host_player
* players - Array
* state

### Player:
* UUID
* account_id
* username
* ping
* ip address
* port
* join_time

### GameHub:
* games - Array
* players - Array
* average_wait
* min_wait
* max_wait

### Friend - DB:
* id
* account_id
* friend_id

### Account - DB:
* id
* username
* email
* encrypted_password
* password_salt

### Leaderboard - DB:
* id
* name

### Object - DB:
* id
* leaderboard_id
* account_id
* name
* value