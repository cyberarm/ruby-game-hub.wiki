Accessible instance variables.
### Game:
* uuid - String
* mode - String or Symbol
* host_player - String
* players - Array
* state - String or Symbol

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