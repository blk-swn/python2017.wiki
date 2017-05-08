This is a project for the 2017 Intro to Python Network Programming class. 

# The operation of client and server applications

Following is a description of how the system should work, including the interaction between the client and server applications:

>(1) Starting applications
>• Server program must start running first. Once the server is up and running, it should wait for a client to >initiate communication. Server should be capable of accepting simultaneous multiple client connections.
>• When a client program starts running, it first prompts the user for a username and a password

(2) User authentication
• This information (username and password) is sent by the client to the server using any method of your choice
• Server checks these against a list of maximum allowable sets of usernames and corresponding passwords it maintains in an external text file (users.txt) (for the suggested structure of the file refer to an example file below). It is your privilege to choose the words used for usernames and passwords and creating the file. The
users file you create must have at least ten users in it. Server code should employ exception handling to deal
with possible error that could arise during opening and reading this file
• Client should get sent a message and disconnected if it attempts invalid username or password more than three
times
• At any given time, only one client should be able to use any given username. If a client attempts to use an
already used username, this will count as an invalid attempt
• If successfully authenticated, the client is welcomed to the server with a message and then allowed to send and
receive messages
(3) Menu options
• Once authentication is out of the way, client program presents the user with a menu of options as follows:
------------------------------------------------------- Menu
--------------------------------------------------------
(1) Get server name and IP
(2) Get statistics (mean, median, minimum, maximum)
(3) Add new organisation
(4) Remove organisation
(5) Quit program
Enter you choice (1, 2, 3, 4 or 5):
(4) Menu option 1
• If the user selects option 1 from the menu, client sends this to the server and then after receiving an
acknowledgement from the server, it prompts the user to enter an organisation name which is also sent to the
server
• Once receiving the organisation name, the server uses information from an external text file (organsations.txt)
(for the suggested structure of the file refer to an example file below) to find the corresponding server name and IP address and if it finds them it sends them back to the client. If it doesn’t, it sends a message indicating that the organisation is unknown to the server. Server code should employ exception handling to deal with possible errors that could arise during opening and reading the file
• Client receives the response from the server, displays it on the screen and then shows the menu again inviting the user to select an option
(5) Menu option 2
• If the user selects option 2 from the menu, client sends this to the server
• Once receiving the option, the server uses information from the same external text file (organsations.txt) to calculate the mean, median, minimum and maximum number of minutes and send them back to the client
• Client receives the response from the server, displays it on the screen and then shows the menu again inviting
the user to select an option
(6) Menu option 3
• If the user selects option 3 from the menu, the client program allows the user to add a new organisation to the
list/file of organisations. It accomplishes this by first prompting the user for a new organisation name, domain name, IP address and number of minutes. This information is sent to the server. Server checks to see if the organisation is not already in the file. If this is the case, it updates the organisation file and informs the user of this outcome. Otherwise, client should get sent a message stating that the organisation is already in the file and disconnected if it attempts to add an already existing organisation for more than three times
(6) Menu option 4
• If the user selects option 4 from the menu, the client program allows the user to remove an organisation from
the list/file of organisations. It accomplishes this by first prompting the organisation name. This information is sent to the server. Server checks to see if the organisation is actually in the file. If this is the case, it removes the data from the file relating to this organisation and informs the user of this outcome. Otherwise (if the organisation is not in the file), client should get sent a message stating that the organisation is not in the file and disconnected if it attempts to remove a non-existent organisation for more than three times
(7) Menu option 5
• If the user selects option 5 from the menu, the client program terminates with an appropriate message