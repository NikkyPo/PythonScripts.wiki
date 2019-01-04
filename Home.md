Welcome to the PythonScripts wiki!

This script contains different functions that intend to work with and clean address data.

The script generally completes the following:
1. Reads a CSV path that the user inputs.
2. Calls the ReadCSV function that will read the CSV path and return a list of columns that are assigned to the variable ColumnOptions.
3. Calls the userSelectColumn function that allows the user to select a column and assigns it to a new variable called AddressColumn.
4. Calls the ColumnEdit function that uses AddressColumn and inCSV as arguments in order to parse the addresses. This is assigned to the variable Address Data and then, the first item (column name) is popped off.
5. Calls the Read2NewCSV function which merges two lists together. This output is assigned to variable savedList.
6. The OutCSV function is called which creates a new csv file. A message is displayed to confirm the process worked.
7. Lastly, the user has the option to repeat the process. Their response is returned.