To Edit the Macabre Configuration. Open the worksheet found here. Do not touch the .csv files, they are generated

![](https://github.com/Vuwij/Macabre/blob/master/Documentation/3.1.png)

Remember to [Enable Macros](https://support.office.com/en-us/article/enable-or-disable-macros-in-office-files-12b036fd-d140-4e74-b45e-16fed1a7e5c6) when starting up. If you do not see the developer menu. It is probably hidden. Find out how at www.google.com

![](https://github.com/Vuwij/Macabre/blob/master/Documentation/3.2.png)

Here you will see several spreadsheets. The Character Spreadsheets are conversation only the spreadsheet information as follows for characters
* State Name - The UNIQUE starting state of the character
* Next State - The next state (similar to a state machine)
* Requirement - Conditions CREATED after entering the state
* Condition - The condition for the state to be visible (If it is false, there would be no option in a multi-select)
* Speaker - Who is speaking during this state
* Dialogue - What is being said
* Action - A list of actions to be performed after the conversation is completed

The rest of the tables should be self explanatory

![](https://github.com/Vuwij/Macabre/blob/master/Documentation/3.3.png)

When your done configuring Macabre, go to the Developer Tab and Macros. Run the Macro ExportSheetsToCSV. It should create the csv sheets that are parsed by the game

![](https://github.com/Vuwij/Macabre/blob/master/Documentation/3.4.png)
![](https://github.com/Vuwij/Macabre/blob/master/Documentation/3.5.png)