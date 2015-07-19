makeConfigBox(contents,x,y,lx,ly,bgcolor,txcolor)

returns: configBox

contents - A table of the contents of the config box. 

x - The x coord of the configbox

y - The y coord of the config box

lx - The width of the config box

ly - The length of the config box

bg color - The background color of the conifg box

txcolor- The text color of the config box

---
configBox's functions:

configBox:setScroll(x,y)

x - The x pos to set the scroll to

y- The y pos to set the scroll to

If the you're moving the Y pos and the X pos is bigger than the text that's on the box, it will reset X to 1.
It will not let you move the x to under 1 nor the y to under 1 or more than what the box contains.

configBox:addScoll(x,y)

x- How much to add to the x scroll

y - How much to add to the y scroll


Adds to the current scroll. If the the current scroll was x 2 y 2 and you did configBox:addScroll(1,1) then it would become X 3 Y 3. You can leave out the X or Y part,for example: configBox:addScroll(nil,1) or config
Box:addScroll(1)


configBox:draw()

Draws the config box
configBox.check(evt)
Checks if you've clicked the config box. evt is a table of events. The event MUST be either mouse_click, mouse_scroll, or mouse_up. Returns the number clicked, starting at 0

What's a config box? It's very similar to what you see in a Source game in the keybinds config. It's a list that can scroll up and down, left and right and displays information. 
Unlike the majority of Game-Engine window functions, this one is object-oriented. I try to keep things you're going to have a lot of as tables containing them all, but things you're rarely going to have more than 1 of object oriented. Game-engine is a mashup of both styles.
