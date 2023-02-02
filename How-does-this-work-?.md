# `main.py` Documentation
This is a Python script that uses the Selenium library and Eel library to scrape data from a webpage and generate events.

## Libraries Used
- `io`: Standard library for I/O operations
- `selenium`: Library for automating web browser activities
- `eel`: Library for making GUI applications using web technologies

## Code Overview
The script starts by initializing the Eel library and exposing a function `generate_events` to JavaScript. The `generate_events` function performs the following actions:
1. Specifies the path to the Chrome binary
2. Creates a new Chrome webdriver
3. Uses the webdriver to load a page specified by `data`
4. Finds the elements containing the event titles in the left sidebar
5. Creates an empty list to store the data
6. Iterates through the event titles, clicking on each to select it
7. Finds the elements containing the title, URL, and event URL in the right sidebar
8. Extracts the text from the event titles, the href attribute of the URL element, and the href attribute of the event URL element
9. Strips the data by removing characters such as `[`, `]`, `"`, and `'`
10. Prints the event details
11. Appends the data for this event title to the list
12. Closes the webdriver
13. Returns the list of data to JavaScript

The script then starts the GUI using the `eel.start` method, which launches an HTML file `index.html`.

# `script.js` Documentation
This is a JavaScript script that calls the `generate_events` function from `main.py` and displays the events in a table.

## Code Overview
The script starts by defining a function `generateEvents` that retrieves the input from an HTML input field, passes the data to the `generate_events` function, and loops through the data to display the events in a table. The script also defines a function `generate_events` that inserts a row in the table for each event and sets the values of the cells in the row to the event title, URL, and event URL. The script finally defines a function `copyData` that copies the data in the table to the clipboard.



# generateEvents()
This function is used to generate events.
- It retrieves the value of an input field with the id "data" and stores it in the variable "data".
- It then calls the `generate_events` function in the Python back-end using eel and passes the "data" variable as an argument. 
- The `generate_events` function in the Python back-end returns a list of event data (title, url, event_url) which is then looped over and passed as arguments to the `generate_events` function. 
- Finally, the input field is cleared by setting its value to an empty string.

# generate_events(title, url, event_url)
This function is used to generate events and add them to an HTML table.
- It retrieves a reference to an HTML table with the id "event-table".
- A new row is inserted into the table, and three cells are added to this row.
- The values of the "title", "url", and "event_url" arguments are then set as the contents of the cells.

# copyData()
This function is used to copy data from the first cell of the first row of an HTML table.
- It selects the data in the first cell of the first row of the "event-table" using `querySelector`.
- A temporary input element is created and its value is set to the selected data.
- The temporary input element is then appended to the body and selected.
- The data is then copied to the clipboard using `document.execCommand("copy")`.
- Finally, the temporary input element is removed from the body and an alert message is displayed to the user to indicate that the data has been copied to the clipboard.

