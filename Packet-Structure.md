If your reading this Page, your most likely either a Contributor to this Repository or your interested in more Detailed Information how this whole thing works. On this Page we will be going in to the Details of Packet structure, they will be Sorted by the Status Code/Op Code they belong to.

If a Field is not specifically mentioned in the Structure, then its not used in Packets of that Op Code and can be included Optionally but is advised to be left out to avoid necessary bloating the Packet Size. For Example in `100` the Field `data` is missing because for the Purpose of Identification the Web-socket doesnt require additional Information but Information that can be used for Identification Purposes might still be send as part of other Op Codes, such as the ID of the User that Logged in to the Web Interface from Op Code `300`.

Note: Internally Op Codes are referred to as `code` but are also sometimes called "type" (as in the type of packet.).

1. `100` - The Packet Structure of this Op Code is as follows: `{ ["code"]: Number }`.
	1. The Number of `type` will always be 100.
3. `101` - The Packet Structure of this Op Code is as follow: `{ ["code"]: Number, ["data"]: String }`.
	1. The Number of Field `type` will always be 101
	2. The string of `data` is the name of the Cookie which has been added or modified.
3. `199` - The Packet Structure of this Op Code is as follows: `{ ["code"]: Number }`.

***

1. `300` - The Packet Structure of this Op Code if send by the Web-socket is as follows: `{ ["code"]: Number, ["data"]: String}`, if send by the Web Interface is as follows: `{ ["code"]: Number, ["data"]: Number }`
	1. The Number of Field `type` is always 300.
	2. The Number of Field `data` if send by the Web Interface is the Account ID of the Username that has logged in to the Web Interface, if send by the Web-socket data is not present.
2. `301` - The Packet Structure of this Op Code is as follows: `{ ["code"]: Number, ["data"]: Array }`
	1. The Number of Field `Type` is always 301.
	2. The field data is omitted if send by the Web Interface, if send by the Web-socket the Array contains the Data-sets of all Devices the Web Interface is allowed to control.
3. `302` - The Packet Structure of this Op Code is as follows: `{ ["data"]: Array, ["code"]: Number }` and the Array Structure of `data` is as follows: `{ ["label"]: String, ["profession"]: String, ["tool"]: String, ["modem"]: { ["side"]: String, ["present"]: Boolean, ["type"]: String }, ["broadcastNetwork"]: Number, ["fuel"]: { ["max"]: Number, ["current"]: Number, ["name"]: String, ["fuelPerItem"]: Number }, ["type"]: String, ["id"]: Number }`.
	1. The Number of `type` will always be `302`.
		1. `label` is always the device´s display name. The label can at any time be changed by the user and will need constant checking if its still correct.
		2. `profession` is always the name of the category what kind of tasks the device is equipped to do. Only turtles can equip tools, therefore on Computers and Pocket Computers this will be empty.
		3. `tool` is always the full Minecraft ID of the currently equipped tool of this turtle or empty if the device is not a turtle. The equipped tool directly decides a turtles "profession".
		4. `modem` is a list containing `side`, `present` and `type`. `side` is always either "left" or "right" as the turtles back already holds its backpack which gives it an inventory. `present` is either true or false depending if any "modem" is present. `type` is always "wireless" because while wired modems do exist, they dont connect to the internet and therefore in practice never show up except to scripts running in the same Minecraft world.
		5. `broadcastNetwork` is never functionally used outside Minecraft but can be used to display what Channel the Device is Broadcasting its Communication for other device to listen in on. This is always a Number in the Range 0-65535.
		6. `fuel` is a list containing `max`, `current`, `name` and `fuelPerItem`. `max` represents how much fuel a turtle can hold, on computers and pocket computers this will be empty (unknown what it will be if fuel consumption for turtles is disabled). `current` represents the amount of fuel the turtle currently has, on computers, pocket computers and turtles with fuel consumption disabled this will be 0. `name` is the Minecraft ID of the Item being used to fuel the Turtle. `fuelPerItem` is how much Fuel 1 Unit of the currently used Fuel Item will add to the `current` Fuel Level.
		7. `type` is either "turtle" for turtles, "computer" for computers or "pocket" for pocket computers. This is only used to know what kind of device we are interacting with. No Point Telling a computer or pocket computer to move or physically interact with the world etc.
		8. `id` is the ID assigned to this device by either Computercraft or the Computercraft Tweaked Mod. this is always a number of 0 or greater. Currently unknown how high it will count.
4. `303` - The Packet Structure of this Op Code is as follows: `{ ["code"]: Number, ["data"]: Number/String }`.
	1. The Number of Field `type` is always 303.
	2. The Field `data` if send by the Web interface is a Number representing ID of the device we request the "type" of, if send by the Web-socket this is a String containing the "type" of the requested device.
5. `304` - The Packet Structure of this Op Code is as follows: `{ ["code"]: Number, ["data"]: Number/String }`.
	1. The Number of Field `type` is always 304.
	2. The Field `data` if send by the Web Interface is a Number representing ID of the device we request the "Label" of, if send by the Web-socket this is a String containing the "Label" of the requested device.
6. `305` - The Packet Structure of this Op Code is as follows: `{ ["code"]: Number, ["data"]: Number/Array }`
	1. The Number of Field `type` is always 305.
	2. The Field `data` if send by the Web Interface is a Number representing the ID of the device we request the "Fuel" of, if send by the Web-socket this is an Array of the following Structure: `"fuel": { "max": Number, "current": Number, "name": String, "fuelPerItem": Number }`.
		1. `max` is the maximum Fuel the Turtle can hold.
		2. `current` is the current Fuel level of the Turtle.
		3. `name` is the minecraft ID of the Fuel used.
		4. `fuelPerItem` is the amount of Fuel one Item will add to "current".
7. `306` - The Packet Structure of this Op Code is as follows: `{ ["code"]: Number, ["data"]: String/Array }`
	1. The Number of Field `type` is always 306.
	2. The Field `data`if send by the Web Interface is a Number representing the ID of the device we request the "Modem" of, if send by the Web-socket this is an Array of the following Structure: `"modem": { "side": String, "present": Boolean, "type": String }`
		1. `side` is a String of either "left" or "right" and represents which side of the Turtle or Computer the Modem is Mounted on.
		2. `present` is a Boolean representing if a "Modem" is present on this device or not.
		3. `type` is a String representing which "Type" of "Modem" is present on this Turtle or Computer.
8. `307` - The Packet Structure of this Op Code is as follows: `{ ["code"]: Number, ["data"]: Number/String }`
	1. The Number of Field `type` is always 307.
	2. The String of Field `data` if send by the Web Interface is the ID of the Turtle we request the "Tool" of, if send by the Web-socket this is the Minecraft ID of the "Tool" this Turtle has equipped. While the Side is not explicitly Mentioned, since Turtle only have 2 "Sides" which can Equip Tools or Modules, this is always the opposite one to the Side mentioned in the "Modem".
9. `308` - The Packet Structure of this Op Code is as follows: `{ ["code"]: Number, ["data"]: Number }`
	1. The Number of Field `type` is always 308.
	2. The Number of Field `data` if send by the Web Interface is the ID of the device we request the "Broadcast Network" of, if send by the Web-socket is the Number of the Channel which the device uses for the "Broadcast Network".