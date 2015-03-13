# Inventory management

### `/inventory`

The collection of all inventory items.

- GET: Retrieve a listing of all existing inventory items. Should support a query parameter "search" that accepts a string by which results can be filtered.
- POST: Create a new resource based on the data included in the request body.

### `/inventory/:tag`

An individual inventory item resource by *asset tag*.

- GET: Retrieve a representation of the specified resource.
- PUT: Update the specified resource with the data included in the request body.
- DELETE: Delete the specified resource.

### `/inventory/types`

Collection of inventory item types

- GET: Retrieve a list of inventory item types. Used to populate inventory type drop-down menus in the app.

# Item Check-In History

### `/inventory/:tag/history`

The collection of check-in records for the specified inventory item.

- GET: Retrieve a list of representations of the entire check-in history of the specified item. Should support JSON or CSV response format.
- POST: Create a new check-in resource for the specified option, based on the data in the request body (in particular, the room ID).

### `/inventory/:tag/history/:num`

The check-in resource with the given sequence number (id) for the inventory item with the given ID.

- GET: Retrieve a representation of the specified check-in record. Should include details for the room and building.

### `/inventory/:tag/history/latest`

An "alias" that points to the latest check-in record for the specified item.

- GET: Finds the sequence number of the most recent check-in record for the specified inventory item and does an HTTP redirect to that URL.

# Reports

### `/inventory/reports/by-type`

Inventory report, by type

- GET: Retrieve the results of running this report. Should support JSON or CSV response format.

### `/inventory/reports/reconciliation`

Inventory reconciliation report

- GET: Retrieve the results of running this report. Should support a query parameter "last-checkin" specify how far back an item's last check-in should be for it to appear on the report. Should support JSON or CSV response format.

# Facilities Management

### `/buildings` - The collection of building records.
- GET: Retrieve a listing of all existing building resources. Should support a query parameter "search" that accepts a string by which results can be filtered.
- POST: Create a new resource based on the data included in the request body.

### `/buildings/:id`

An individual building resource

- GET: Retrieve a representation of the specified resource.
- PUT: Update the specified resource with the data included in the request body.
- DELETE: Delete the specified resource.

### `/buildings/:id/rooms`

The collection of room resources for the specified building.

- GET: Retrieve a listing of all existing room resources associated with the specified building. Should support a query parameter "search" that accepts a string by which results can be filtered.
- POST: Create a new room resource, associated with the given building, based on the data included in the request body.

### `/buildings/:buildingid/rooms/:roomid`

An individual room resource associated with the specified building resource.

- GET: Retrieve a representation of the specified room resource.
- PUT: Update the specified room resource with the data included in the request body.
- DELETE: Delete the specified room resource. Rooms that have been included as part of an inventory item's check-in history cannot be deleted.

### `/buildings/:id/rooms/:roomid/inventory`

An individual room's collection of inventory items.

- GET: Retrieve the collection.
