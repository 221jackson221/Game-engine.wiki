makeConfigBox(contents,x,y,lx,ly,bgcolor,txcolor)

contents - A table of the contents of the config box. 

x - The x coord of the configbox

y - The y coord of the config box

lx - The width of the config box

ly - The length of the config box

bg color - The background color of the conifg box

txcolor- The text color of the config box

What's a config box? It's very similar to what you see in a Source game in the keybinds config. It's a list that can scroll up and down, left and right and displays information. 
Unlike the majority of Game-Engine window functions, this one is object-oriented. I try to keep things you're going to have a lot of as tables containing them all, but things you're rarely going to have more than 1 of object oriented. Game-engine is a mashup of both styles.