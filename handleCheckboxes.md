handleCheckboxes(checkTable,events)

Returns: nothing

checkTable - The table full of checkboxes
events - The table of events

But, wait, if this returns nothing, how do I know if my checkbox has been clicked?
In the checkbox's table, it the variable "on" will be true or false. so, for example, by checking checkTable[2].on