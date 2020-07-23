
## Test cases:
Junit tests were really hard to write due to the fact that it would be testing a GUI and that the GUIs themselves have controllers with all their information that can't exactly be accessed by the Main class. Instead, I had to do test cases.

## Test #1: Server is Running
1. Run the server by pressing the start button. Since it's port is 5555 by default.it should start listening automatically.
- This should display "Server listening on port 5555" with a new console window.
2. Click the Stop Server button to stop the server.
- This should bring back the server starter window.
3. Click the close button to close the server.
- This should close the application peacefully.

## Test #2:  Server stops listening for connections
1. Run the server by pressing the start button with the port 5555.
- This should display "Server listening on port 5555" with a new console window.
2. Write #stop in the console text field.
- This should display "Server has stopped listening for connections" in the console.
3. Write #start in the console text field.
- This should display "Server listening on port 5555".
4. Exit the application with steps 2 and 3 of Test #1.
- This should close the application peacefully.

## Test #3: Server can't start if already started
1. Run the server by pressing the start button with the port 5555.
- This should display "Server listening on port 5555" with a new console window.
2. Write #start in the console text field. 
- This should display "Server already started"
3. Click on stop server and the Close button to exit the application.
- This should close the application peacefully.

## Test #4: Server port invalid.
1. Run the server but instead of leaving the 5555 by itself, try putting in a string like "a" in the text field.
- This should pop up an alert window asking "enter a valid port".
2. Press the close button to close the application.
- This should close the application peacefully.

## Test #5: Server port out of range.
1. Run the server but instead of leaving the 5555 by itself, try putting in a string like "65536" in the text field.
- This should pop up an alert window asking "enter a valid port" because it is out of range for the ports.
2. Press the close button to close the application.
- This should close the application peacefully.

## Test #6: Setting a new port while started
1. Run the server by pressing the start button with the port 5555.
- This should display "Server listening on port 5555" with a new console window.
2. Write "#setport 1" in the console text field.
- This should display "Error: You can't change hosts if you're already connected to port 5555"
3. Click on stop server and the Close button to exit the application.
- This should close the application peacefully.

## Test #7: Setting a new port correctly
1. Run the server by pressing the start button with the port 5555.
- This should display "Server listening on port 5555" with a new console window.
2. Write "#close" to stop the server.
- This should display "Server is now closed. Server has stopped listening for connections."
3. Write "#setport 1" in the console text field.
- This should display "You are now set to: 1" 
4. Write "#getport" in the console text field.
- This should display "You're connected to host 1"
5. Click on stop server and the Close button to exit the application.
- This should close the application peacefully.

## Test #8: Client with no server
1. Click the login button without inputting anything. If the username field is left blank it logs you in as "User"
- This should pop up an error window saying "Could not connect to server, try again."
2. Press the close button to close the application.
- This should close the application peacefully.

## Test #9: Client invalid port
1. Before clicking the login button, replace the "5555" with a string like "a".
- This should pop up an error window saying "Enter a valid port".
2. Press the close button to close the application.
- This should close the application peacefully.

## Test #10: Connecting Client to Server
1. Run the server application and click start.
- This should display "Server listening on port 5555" with a new console window.
2. Run the Client application and click login.
- This should display "User has logged in. There are no other connections" for the client.
- This should display "New Connection: User" for the server.
3. Press the Stop Server Button for the Server and the logout button for the Client followed by the close button for both.
- This should close the applications peacefully.

## Test #11: Connecting two Clients to Server
1. Follow the same steps as test#10.
2. Connect another Client called User1 to the server.
- This should display "User1 has connected" for both clients but the User1 client receives "Clients Connected: User , User1" and the server receives "New Connection: User1"
3. Press the Stop Server Button for the Server and the logout button for both the Client followed by the close button for all three.
- This should close the applications peacefully.

## Test #12: Displaying messages on Server and Client
1. Follow the same steps as test#10.
2. Type "Hello" in the console.
- This should display "SERVER MSG> Hello" in both the Console and ChatBox.
3. Type "Hello" in the Client Chatbox.
- This should display "User: Hello" for all client and "Message received: Hello from 127.0.0.1 (127.0.0.1), loginID: User" for the server.
3. Press the Stop Server Button for the Server and the logout button for both the Client followed by the close button for all applications.
- This should close the applications peacefully.

