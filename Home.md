# REC-HEX
## An implementation of the game [Hex](https://en.wikipedia.org/wiki/Hex_(board_game)) using the Godot game engine.
<img src="https://github.com/zoth/rec-hex/blob/master/scenes/rec_hex_board.svg" width="200">

Instead of hexagon shaped cells, I'm using rectangle shaped cells. That way I can have a square-shaped game board instead of the rhombus-shaped one like you usually see in Hex games. A square game board is a nicer design for a screen. 

So that's why I call this project rec-hex.
***
### Rules
One player is assigned light gray and the other gets dark gray. Players take turns setting their color in an unassigned cell. The goal of each player is to form a connected path that links their sides of the board. Light gray will try to connect the left and right sides and dark gray will try to connect the top and bottom sides.