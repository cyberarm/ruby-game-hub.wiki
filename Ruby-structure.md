Accessible instance variables.
### Game:
* uuid - String
* mode - String or Symbol
* host - String
* players - Array
* state - String or Symbol

### Server:
* uuid - String
* ip_address - String
* port - Integer
* players - Integer
* max_players - Integer
* game_data - Array or Hash

### Player:
* uuid - String
* account_id - Integer
* username - String
* ping - Float
* ip_address - String
* port - Integer
* join_time - Time

### GameHub:
* games - Array
* servers - Array
* players - Array
* average_wait - Float or Integer
* min_wait - Float or Integer
* max_wait - Float or Integer

### Friend - DB:
* id - Integer
* account_id - Integer
* friend_id - Integer

### Account - DB:
* id - Integer
* username - String
* email - String
* encrypted_password - String
* password_salt - String

### Leaderboard - DB:
* id - Integer
* name - String

### Object - DB:
* id - Integer
* leaderboard_id - Integer
* account_id - Integer
* name - String
* value - String or number