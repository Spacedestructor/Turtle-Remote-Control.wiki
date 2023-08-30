Your on this Page either because your a Contributor to the Repository or a User who is curious what changes you can expect in the future.
The Entries on the List are in the order we came up with them, not the order they will be implemented.
We will also not provide any set Dates or Time estimates how long it will take us to Implement these Features.

Currently we have on the To-do List for the Web Interface:
1. Login via Twitch (optionally even also via YouTube or other even more obscure platforms in terms of Integrations.)
	1. This will allow the ability to assign a Device to a specific User or List of Users, any User not on this List will be excluded from the ability to influence this Device.
2. Give Instructions/List of Instructions to the web-socket that the given Device/Devices should Perform.
3. 3D Rendering of Data the Web Interface knows about a Device.

Currently we have on the To-do List for the Web Socket:
1. Implementation of the Web Interface´s request all Data on the web-socket side.
2. Implementation of the Web Interface´s Request of individual Data.
	1. This is a list of existing Device Data: label(all), profession(turtle), tool(turtle), modem(turtle, computer), broadcast network(all), fuel(turtle), type(all), id(all).
3. Sending Updates to the Web Interface as Data changes.
4. Ability to Provide the Devices with the `startup.lua`, `init.lua` and/or `rc.lua` Files as requested.

Currently we have on to To-do List for the Devices:
1. Catch the Devies up to the Web Interface and the Websocket.
2.  Return all relevant Data after an individual Instruction has been completed if it was a Single Instruction Request, return after all Instructions have been completed if it was a Request with Multiple Instructions.