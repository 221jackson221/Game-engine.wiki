game.loadMap(filename,scrollx,scrolly,background,textcolor,text)
`Returns: map`
`filename - The path to the map. Maps should be single files that are giant serialized tables`
`scrollx - How much offset in the x coord. 1 would mean the map is +1, so a pixel on the very left would then become 1 pixel more to the right `
`scrolly - How much offset in the y coord. 1 would mean the map is +1, so a pixel at the top would go down 1 pixel. `
`background - The background color for nonexistent pixels `
`textcolor - the textcolor for nonexistent pixels `
`text - The text in nonexistant pixels`

`This is the format for maps that are saved as serialized tables. This is mostly used for loading maps that have been uploaded, then saving them.`