(Based on Original All the Team Design with focus on [Team 7 Design Doc](https://docs.google.com/document/d/17LdthtmzmdrGW1asYWCBkHTMn2I0r00SqIjjt1Tk2cE/edit))

# User Stories

## Generic User Interface goals.

The user should be able to navigate seamlessly back and forth between the interfaces. 

* Interface should operate on the principle of least surprises.
* Interface should also be transparent to Mobile and Tablet interfaces.
 
_Acceptance criteria:_ User does not have any hiccups.


## Login:
A user should be able to log in to the inventory system to be able to access the various tools.

* All features of the inventory system require the user to be logged in to access them.

[All references to “user” in subsequent stories will imply an authenticated user unless otherwise noted.] 

_Acceptance criteria:_ User successfully logs in to Add, Create, and Modify data. 


## Create Facilities: 

A user should be able to create and update facilities information so they can assign inventory items.
 
* The user should be able to create a new ​building​ record, including its​ name​ and description.​
* The user should be able to add ​room​ records to the ​building ​records, each with their own ​name​ and ​description.​
 
_Acceptance criteria:_ User can create facility data. 


## Update Facilities:

* The user should be able to edit the ​name a​nd ​description​ fields of both ​rooms ​and buildings​ after the records have been created.

It would be useful to allow reassignment when editing an ​inventory item ​instead of having to go through the full room­-by­-room check­-in procedure and to have easy access to the item's assignment history. 

_Acceptance criteria:_  User can change and update facility data.


## Delete Facilities:

* The user should be able delete a building and room record records have been created.

It would be useful to allow reassignment when editing an ​inventory item ​instead of having to go through the full room­-by­-room check­-in procedure and to have easy access to the item's assignment history. 

_Acceptance criteria:_  User can delete facility data.


## Add Items:

A user should be able to create and update inventory information and assign inventory items to rooms.

* The user should be able to selects an ​inventory item type​. This will display the appropriate input fields for that type:
** Asset tag (a unique identifier), item name/description, serial number, funding source
** Computer: CPU, RAM, hard disk size, OS, admin/teacher/student/institution check-boxes
* The user should also be able to make an initial ​room​ assignment when creating the
inventory item​. This creates the first record in that ​item​'s ​room assignment history. 

_Acceptance criteria:_  Adding an item to the database.


## Update Items:

A user should be able to change information regarding an item

* The most significant change, is that items will probably move around, so that should probably be the easiest thing to do.

_Acceptance criteria:_  Updating of an item's information.


## Delete Items:

A user should be able to delete and  inventory information and remove inventory items from a rooms.

_Acceptance criteria:_  Delete an item from the database.


## Scan Barcode:

When selecting an item, a user should be able to point the device at a bar code, and retrieve items bar code number, and relevant information.

_Acceptance criteria:_  Pointing device at bar code and reading bar code.


### Shortcut Barcode Check in / Update:

A user should be able to scan an item's barcode to complete a "check­-in" in the inventory system.  IE Add a Device
 
* Selecting an ​inventory item​ brings up an interface to scan the ​item'​s asset tag. If the barcode matches, a "check­-in" record is added to the ​item'​s ​room assignment history​.
* The user should be able to scan a new item that is not already assigned to a selected room.
* User should be able navigate seamlessly to the “ADD A DEVICE” interface from the home interface.
* User should be able to select a particular school and a particular classroom/office from the dropdown to add a device
* If the user selects a particular school in the drop down, the corresponding classroom/office should be available in the drop down
* If the user went ahead and tried to select classroom/office from the dropdown without selecting a school then appropriate message should be shown to the user, requesting to select a school before proceeding further.
* For a selected school and classroom/office the user should be able to select in which mode of operation the user wants to add a device.
* The user can choose the option of ‘Add Multiple Devices’ or ‘Add a Single Device’ to add a device.
* The user should be able to navigate seamlessly to the appropriate interface for the selected mode of adding a device.
* In the ‘Add Multiple Devices’ mode, the user should be able to scan the barcode ( a unique numerical id identifying the asset) for each of the item and after scanning each item the user should have a choice of scanning another item or not.
* After scanning all the items the user should be able to submit the scanned bar code data to the database.
* In the ‘Add a Single Device’ mode, the user should be able to scan the barcode ( a unique numerical id identifying the asset) for a particular item and be able to submit the scanned bar code data to the database.

_Acceptance criteria:_  Device successfully reads a barcode and translates the data into the relevant forms.


## Search For Item:

* User should be able to search the database for a specific aspect (location or item) and return the information related to that search.
* Data should be presented in a table format.

_Acceptance criteria:_ Successful search of database for rooms and items.



## Generate Report of Room:
A user should be able to view a report of a single item's assignment/check­in history. 

* This report should be accessible from the ​item​information edit screen or from any of the later screens that aggregate ​items​by type, room, or building.
* The report should be accessible as a formatted screen within the inventory system, but export to an Excel­compatible format should be supported.
* By default, the report should list the item's check­in history in reverse chronological order (most recent check­ins at the top) and include columns for building and room assignment and the ​check­in type:​initial, check­in, or re­assignment.
* A graphical indicator should show if the item has not been checked in recently.
* Make sure reports conform to 'Technology Readiness Survey'.
 
_Acceptance criteria:_ User selects an inventory item and is presented with a location check­in history. 


## Generate Report of by item type:

A user should be able to view a report of inventory items aggregated by item type.
 
* This report should be accessible from the inventory system's main menu.
* The user should be able to select from a list of ​inventory item types​to view all items of that type.
* The report should be accessible as a formatted screen within the inventory system, but export to an compatible format should be supported.
* The report should list all items of the given type, with columns for building and room assignment, the item's details as appropriate (amount of memory for computers, etc.), and the most recent check­in date. The table should be sortable by any of the columns.
* A graphical indicator should show if an ​item​has not been checked in recently.
* Make sure reports conform to 'Technology Readiness Survey.
 
Acceptance criteria: User selects inventory report and is presented with a report of all inventory aggregated by item type.
 

## Import Excel Data:
As a super admin, I want to be able to import excel files into the DB so that data can be quickly stored into the DB. 

* The system will be able to identify me as different from normal user.
* The system will let me choose in which school's database the files will be uploaded to.
* If any record has some important fields missing (such as serial number), the system will notify me and suggest solutions.
* After the files are successfully uploaded in the DB, the system will acknowledge this action. 

_Acceptance criteria:_

 

## Item Details:
 
A user should be able to display an item's details whenever that item is visible in the application.
 
* In the tables displayed in the by­ type and by ­room reports, each ​item​should link to the corresponding item detail screen.
 
_Acceptance criteria:_ A user selects a visible item in the application, and is presented with that item’s detailed information. 

 
## Missing Item Notification:  

As a user I want to find if any device has not been scanned for a given location and given time period.

* User should be able navigate seamlessly to the “FIND A MISSING DEVICE” interface from the home interface.
* User should be able to select a particular school and a particular classroom#/office from the dropdown to retrieve missing device information.
* If the user selects a particular school in the dropdown, the corresponding classroom#/office should be available in the dropdown
* If the user went ahead and tried to select classroom#/office from the dropdown without selecting a school then appropriate message should be shown to the user, requesting to select a school before proceeding further.
* For a selected school and classroom#/office the user should be able to select the time period for which the user wants to retrieve the missing device information.
* The default time period should be system date, which reports the all the devices that has not been scanned as of the system date.
* The user should be able to select other time periods also to retrieve the missing device information.
and the other options are ‘Last 1 week’, ’Last 1 month’ and ’Last 6 month’ .
The user should be able to retrieve the missing device information for the selected filtering criteria. 

_Acceptance criteria:_


# Interface Flow

[Flow Chart](https://drive.google.com/open?id=0ByeMvlBTKM3vNVRfcjhtZHdvU0E&authuser=1)


# Mock Ups
(Mock Ups done with [Pencil GUI Designer](http://pencil.evolus.vn/))


[Welcome Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vVllIczVjSnhSeGs&authuser=1)

[Welcome Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vMjdSaG1mLTJYbmM&authuser=1)

[Select Building Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vRXRpeWo2X21ZQlE&authuser=1)

[Select Building Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vekNHM1l3VmtQdUk&authuser=1)

[Building Info Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vdlJ6V21CMnZCek0&authuser=1)

[Building Info Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vR2d5SnAwcU9Oc1k&authuser=1)

[Select Room Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vT2R1OTlYV2dXcWs&authuser=1)

[Select Room Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vV1dRR3NkWG1fOFE&authuser=1)

[Room Info Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3va2dfUkhiMGMwQlk&authuser=1)

[Room Info Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vTk9jcTFrekRWanM&authuser=1)

[Check-In Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vS1FWVUpDd2lsZnc&authuser=1)

[Check-In Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vOEZDY2c5U3ZfSlU&authuser=1)

[Scan Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vNU82aWtsOG9KNlU&authuser=1)

[Scan Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vYVVzdFVDN0xkZVk&authuser=1)

[Search Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vUThIU3U4YXQydHM&authuser=1)

[Search Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vREQxQnZMRENBS00&authuser=1)

[Item Info Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3va3YtU2diZkdTeGM&authuser=1)

[Item Info Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vcUktM2dDbnk2bXM&authuser=1)

[Report Item History Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vc3U2ZmY1RFJIZEE&authuser=1)

[Report Item History Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vZHFzdGR1aDhjRkU&authuser=1)

[Report Item History by Type Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vc3U2ZmY1RFJIZEE&authuser=1)

[Report Item History by Type Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vUnZmTGFzeXNxMjA&authuser=1)

[Report Item Reconciliation Desktop](https://drive.google.com/open?id=0ByeMvlBTKM3vMFUyOEQ1Z1MybkU&authuser=1)

[Report Item Reconciliation Mobile](https://drive.google.com/open?id=0ByeMvlBTKM3vTFc2ZGhIRVNDaFE&authuser=1)


Code Done with [BootStrap](http://getbootstrap.com/)

[Live Link](http://www.cs.uky.edu/~ywi224/CS616/index.html)
