addPlayer(baseColor,textColor,text,drawx,drawy,map,noneIsCollision)

baseColor - The background color for the player

textColor - The text color for the player

text - The text that's on the player

drawx - The X coord the player will draw to the screen on

drawy - The y coord the player will draw to the screen on

map - The map the player is in

noneIsCollision- If the player tries to move onto a nonexistant pixel, true will not allow him

Returns: player

player:setPos(x,y)

Sets the players position to x y unless something solid is in the way


Self-explanatory:

player:moveUp()

player:moveDown()

player:moveLeft()

player:moveRight()

player:kill()

Deletes the player. Unconfirmed working or broken.

player:restyle(...)

I won't list the input, it's the same for the addPlayer function

player:draw

Draws the player onto the screen

----

Variables you should know:

player.x -The x coord of the player

player.y - The y coord of the player

When drawing the map, you're going to want to do this:
map.render.blit(player.x,player.y)
This will render the map at the player's x and y coord. See "testgame" bundled with Game-Engine.

