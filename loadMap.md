game.loadMap(filename,scrollx,scrolly,background,textcolor,text)
returns: map

filename - The path to the map. Maps should be individual folders with a file called binary, and a file called table.

scrollx - How much offset in the x coord. 1 would mean the map is +1, so a pixel on the very left would then become 1 pixel more to the right

scrolly - How much offset in the y coord. 1 would mean the map is +1, so a pixel at the top would go down 1 pixel.

background - The background color for nonexistent pixels

textcolor - the textcolor for nonexistent pixels

text - The text in nonexistant pixels

This is the new format. It offers up to 85% or more reduction in size verses loadMapOld. It cannot, however, be uploaded to Pastebin nor Github.