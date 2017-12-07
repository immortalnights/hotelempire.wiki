* add more facilities to facilities json
* display room settings on the room cards
* filter facilities to their rooms
    * Each facility should define which room it is applicable to using a new `availableTo` array
    * When displaying the available facilities when editing a room, only show the facility if the facilities `availableTo` array contains the current room type. (Use _.contains)
    * The filtering can be done in the Collection view filter function (Add a viewFilter (https://marionettejs.com/docs/master/marionette.nextcollectionviewadvanced.html#nextcollectionviews-filter) to the collection view).
* track allocated rooms in hotels
    * When a room is edited the Hotel class should update the available rooms. It should listen to the rooms collection allocated event.
* calculate costs for room changes
    * Rather then assigning a defined cost to the rooms types and facilities, use a multiplier. Therefore a allocation a single room would cost (for example) 1000, the double room has a multiplier (for example) of 2 and thus costs 2000.
    * Apply a multiplier to all room types and facilities.
    * Within the room edit view, define the base room and facility cost.
    * When the player changes the form, calculate the cost based on the base cost and the multiplier.
    * Update the "cost" display on the form
* apply cost for editing rooms
    * Need a player object or somewhere to store the player money.
    * Deduct from the player money, the cost of the room allocation and facilities when applied
* convert room edit screen to dialog
* implement main layout
    * add information bar
    * add hotel banner
    * add main navigation (bottom)
* add main menu
    * continue game
    * save game
    * options
    * quit
* add staff management
* add reports