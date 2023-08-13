When your looking at this Page, most likely your either a Contributor to this Repository or a User who just encountered an Error or Status Info and wants to know more about the Op Code you Received.

Detailed Information about the Packet Structure and the structure in the "data" Field is available on the [Packet Page](https://github.com/Spacedestructor/Turtle-Remote-Control/wiki/Packet-Structure).

This is a Complete list of all Op Code Ranges and a brief description about Specific Op Codes within these Ranges.
1. `100-199` Identification and updating of Identification related data. (Such as: Initial Identification, updating specific Identification related data or removal of Identification related data.)
	1. `100` Initial Identification of the Web Interface, Turtle, Computer or Pocket Computer upon establishing Connection to the Web-socket.
	2. `101` The Sender of a Packet with this OpCode has set or modified a connection cookie.
	3. `199` Disconnect Notification from a Web Interface, Turtle, Computer or Pocket Computer.

***

2. `200-299` Turtle, Computer and Pocket Computer Data Transfer to and from the Web-socket. (This contains anything not covered by the `100` and `400` Range. like Status updates, instructions/list of instructions the device should perform etc.)

***

3. `300-399` Web Interface Communication to and from the Web-socket. (This Contains anything not covered by the `100` and `400` Range. Like Requesting Information about devices, what instruction/list of instructions the device should perform etc.)
	1. `300` If send by the Web-socket the Web Interface has been given a new Device or List of Devices the User is allowed to Control. If send by the Web Interface this Informs the Web-socket what User has Logged in to the Web Interface.
	2. `301` The Web Interface is Requesting all Data about all Devices.
	3. `302` The Web Interface is Requesting all Data about a Specific Device.
	4. `303` The Web Interface is Requesting the ID of a specific Device.
	5. `304` The Web Interface is Requesting the Type of a specific Device.
	6. `305` The Web Interface is Requesting the Label of a specific Device.
	7. `306` The Web Interface is Requesting the Fuel of a specific Turtle.
	8. `307` The Web Interface is Requesting the Modem of a specific Turtle/Computer.
	9. `308` The Web Interface is Requesting the Tool of a specific Turtle.
	10. `309` The Web Interface is Requesting the Broadcast Network of a specific Device.

***

4. `400-499` All Error Codes are here, regardless if they are General Errors or Related to any of the other Ranges.