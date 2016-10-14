## Before starting
The application uses the same code from various DPS meters to receive and decrypt Tera data, therefore it requires to be opened before launching Tera.

## Data collecting
### Character list
TCT will parse character list data during the "tunnel" animation that happens when connecting to the selected server. A notification which showing succeful connection will be displayed in this moment. 
Data that can be collected for each character at this point:
* name
* class
* laurel
* guild name
* guild logo*
* last online
* last location

(*) guild logo image file will not be downloaded automatically. It will be received when the user clicks on one character. This will happen only the first time you use the app, since the image will be saved and displayed correctly from that moment on.

### Character logged in
TCT will parse the data received during loading screen. This includes inventory and vanguard window data. A notification showing "[character_name] logged in." will be displayed. Also the chosen character will become the "selected" character and its info will be displayed in the right-hand section of the main window.
Data collected at this point:
* Goldfinger Tokens amount
* Elleon's Marks of valor amount
* Vanguard credits
* Vanguard dailies
* Vanguard weeklies
* Crystalbind time left

**Note:** any other character can be selected by clicking on the list on the left-hand side of the main window. This will not interfere with the data collected, which will be used to update only the currently logged in character's info.

### UI Windows
Much of the data used in TCT is sent from the server when opening related UI windows:
* Inventory window (I): Goldfinger Tokens and Marks of Valor are updated every time the user opens inventory window
* Vanguard window (H): credits, weeklies, dailies will be updated every time the user opens Vanguard Initiative window
* Character window (P): dungeon entries are updated when the user opens character window

### Dungeon engaged
When a dungeon is engaged (first hit dealt/received after entering a dungeon) a notification will be displayed and available daily runs for that dungeon will be updated accordingly.

### Visiting new sections
Tera world is divided into "sections" (for example Highwatch is divided into more section like Bazaar, Hall of Arms, Court of Enlightenment, etc.). Every time a character moves to a new section, character location is updated and log message is displayed (if the section is not part of the same area). When this happens, a crystalbind check is also performed, but no notifications are showed unless the player is in one of the "risky" dungeons (SSH, SSN, MM, DFN, DFH - customizable in the future).

### Teleporting
Crystalbind update is also performed upon teleporting, since buffs/debuffs are refreshed during teleport. If the player just teleported to one of the "risky" dungeons, a crystalbind check will be performed and a notification will be showed if needed.
Inventory and vanguard data are also received during teleport, so tokens and vanguard data will be updated too.

### Abnormality begin/end
Abnormality_begin and abnormality_end are messages sent from the server when a new buff/debuff affects a player. Abnormality_begin contains info about a new started buff/debuff, like id and duration; abnormality_end is used to communicate that a certain buff/debuff had ended.
When one of these two messages are received, TCT parses them to update crystalbind status accordingly.

### Vanguard completed
Upon clicking the "Completed" button for a finished quest in Vanguard window, a notification will be showed, displaying earned credits for that particular quest. Also that credit amount will be added to current character's vanguard credits.