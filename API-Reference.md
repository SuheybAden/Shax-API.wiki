# Request Types
There are 5 main types of requests that you can make to the API:
1. A request to join a game (join_game),
2. Place a game piece (place_piece),
3. Remove a game piece (remove_piece),
4. Move a game piece (move_piece),
5. Or Leave a game/waiting queue (quit_game)

The type of request you are making is indicated by the `"action"` parameter in your JSON request. This parameter must be included in any requests you make to the API.

# `join_game` Request
All `join_game` JSON requests must include the following parameters:
* `game_type`

All responses to `join_game` JSON requests will include the following values:
* `success`

# `place_piece` Request
All `place_piece` JSON requests must include the following parameters:
* 

All responses to `place_piece` JSON requests will include the following values:
* `success`

# `remove_piece` Request
All `remove_piece` JSON requests must include the following parameters:
* 

All responses to `remove_piece` JSON requests will include the following values:
* `success`

# `move_piece` Request
All `move_piece` JSON requests must include the following parameters:
* 

All responses to `move_piece` JSON requests will include the following values:
* `success`

# `quit_game` Request
No additional parameters are required for `quit_game` JSON requests.

All responses to `quit_game` JSON requests will include the following values:
* `success`

# Requests with an Invalid `action` Value
Any requests with an unknown or missing value for the `action` parameter will be ignored and only return an error message to the client. 
