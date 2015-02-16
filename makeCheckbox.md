makeCheckbox(x,y,onbgcolor,ontxcolor,offbgcolor,offtxcolor,ontext,offtext,def,clickable,table)

Returns: The checkbox added to the table you specified, or in a new table.

x- The x coord the checkbox is at

y - the y coord the checkbox is at

onbgcolor - The background color while on
ontxcolor - The text color while on
offbgcolor - The background color while off
offtxcolor - The text color while off
ontext- The text while on
offtext- The text while off
def - Weather it is on or off when first created
clickable - Weather or not you can click it to change it

table - If specified, it will add the checkbox to the table you put in. Otherwise it will make one for you.


Functions for table returned:
For this, we're going to assume this is the first checkbox in the table.
checks[1]:adjust()

This has the same input as makeCheckbox. It's an easy way to change a checkbox on the fly

checks[1]:setToggled(toggled)

If toggled is true, then the checkbox will be toggled. Else it won't be.