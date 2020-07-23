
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

## Test #3:

## Test #4:

## Test #5:

## Test #6: