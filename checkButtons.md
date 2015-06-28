checkButtons(buttonsTable,eventsTable)

Returns: The text of the button clicked, and the number

buttonsTable - A table where all the buttons you want to check reside

eventsTable - The table of events from coroutine.yield() (or os.pullEvent() if you don't know coroutines)

Note: You don't need to make sure the event is mouse_click ! This function does it for you.