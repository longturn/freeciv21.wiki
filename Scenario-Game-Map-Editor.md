This page is about writing a map editor.

# From Gtk

Legacy Freeciv has a scenario/game map editor available in the GTK client (the v3.22 one is most feature rich). There is an [open issue](https://github.com/longturn/freeciv21/issues/580) to port this feature over to Freeciv21. This wiki page is a scratch pad that the team can use to iterate on design ideas and principles so we can break the work into sub-issues and eventually PRs.

**Note**: The Legacy Freeciv Qt client does not have a map editor either, so we are creating from mostly net new. We can take some helper functions from Legacy Freeciv to aid us. All the UI/UX will be new.

## How GTK Client does things
In GTK, the editor is invoked from the Edit menu  (Edit -> Editing Mode toggle) and then a base toolbar pops up on the bottom of the map view.

![image](https://github.com/user-attachments/assets/cca2c127-1f82-45a9-820c-5568ac6fe611)

The icon options from left to right:
* Close (x)
* Change Tile Terrain
* Change Tile Terrain Resources
* Change Tile Specials
* Modify Roads on Tile
* Create a Military Base
* Create a Unit
* Create a City
* Modify Player’s tile knowledge
* Place a player start position
* Tile Copy/Paste Tool
* Player Section
* Property Editor

If you click on "change tile terrain", then the selected terrain will show on the left side panel. Clicking on the tile in the left side panel brings up a terrain type selector from the loaded tileset. The behavior is the same for the first 6 options (to create a unit). Here is a sample:

![image](https://github.com/user-attachments/assets/ebc192e3-20e5-459f-9f9d-92f881a55eda)

Place a City is pretty simple, click the option on the toolbar and then click a tile on the map. The city is created and the city dialog pops up.

Selecting a nation in the drop down, changes you to viewing/managing that particular nation.

Lastly, click the property editor it brings up a tabbed interface:

![image](https://github.com/user-attachments/assets/b36835e5-79f5-45f5-bff4-3655e4536636)

If you middle-click on a tile on the map, then the property editor will pop up to the tile tab. In one place you can change the tile terrain, resources, specials, roads, and bases in one place.

If you place a start position flag on the map from the toolbar, you can edit its properties with a middle click. You can then set which nation for the particular start position. Default is "all nations".

Similar to start position, you can edit the unit's properties with a middle click.

The city tab option is probably the most powerful. You can place a city on the map, then with a middle-click you can change all kinds of properties related to the city. Things such as pre-build improvements, where the granary is, how many shields are in place, etc.

The last two tabs (player, game) are not map specific and are more to do with the nations in the game/scenario and holistic game values (such as the game is a defined scenario)

## Freeciv21 Implementation

Each of these steps could be a PR.

### 1. Create a new menu called "Develop" or something. 

Not Edit. Make the Menu hidden by default and we can have an interface option to toggle it on/off. Reason I'm leaning Develop for the menu name is we could make an Lua script editor and add there. I think there is an existing Lua script interpreter, so a menu item could be added for that.

* Move Game -> Tileset Debugger to new Develop Menu

### 2. Create a new toggle (on/off) menu item called Map Editor. When Develop -> Map Editor is enabled

* Hide unit controls bar
* Hide the mini-map and turn done button
* Hide the chat line
* Entire map is visible
* Opens new qWidget (blank w/ "WIP" shown or something basic)

When the new qWidget is either closed or the menu item is disabled, all the things are activated again.

### 3. Develop a new qWidget

* Floats like the Unit Controls bar
* Nation Selector of the nations currently in the game. When a nation is selected the map moves to that player for editing
* Add a qTabBar with the following tabs:
  * Tile
  * Start Position
  * Unit
  * City
  * Player
  * Game

### 4. Tile Tab

**Note**: Maybe we can reuse some code from the tileset debugger here as many of the features are going to overlap.

* Pick Tile button
* pixmap box to show the image of the selected tile w/ attributes:
  * X
  * Y
  * Native X
  * Native Y
  * Continent Number
  * Terrain Type (e.g. Grassland, Jungle)
  * Resource (if any)
  * List of Specials
  * List of Roads
  * List of Bases
  * Tile Label
  * Tile Visibility
* Edit buttons next to Terrain Type, Resource, Specials, Roads, Bases, Label
  * Terrain Type will load a frame to the right with a list of all the terrians. You pick one and click OK to apply or Cancel.
  * Resource will load a frame to the right with a list of all the potential resources by the terrain type. You pick one and click OK to apply or Cancel.
  * Specials will load a frame to the right with a list of all the available specials with check boxes next to them (present). You pick the ones you want and click OK to apply or Cancel.
  * Roads will load a frame to the right with a list of all the available roads with check boxes next to them (present). You pick the ones you want and click OK to apply or Cancel.
  * Bases will load a a frame to the right with a list of all the available bases with check boxes next to them (present). You pick the ones you want and click OK to apply or Cancel.
  * Label will bring up a a frame to the right to allow you to edit the label on the tile. Enter in the value and click OK to apply or Cancel.
  * Visibility will bring up a a frame to the right with a list of nations that have "seen" the tile. If none are selected then its dark.

### 5. Start Position Tab

* Pick Tile button
* pixmap box to show the image of the selected tile w/ attributes:
  * X
  * Y
  * Native X
  * Native Y
  * Continent Number
  * Nation Name (if a start position has been placed on the tile)
* Edit button -- opens a frame to the right
  * Nation Selector
  * Ok button to apply the start position for the selected nation.
  * Cancel button to not do anything

### 6. Unit Tab

* Select Unit drop down (list of all units already on the map for the nation selected at the top)
* Pick Unit button (similar to Pick Tile, allows you to select a tile you can see on the map w/ a unit on it)
* Create Unit button -- a frame to the right opens
  * Select Unit drop down (list all the unit types in the game based on the ruleset)
  * Place Unit button -- activates the tile selector and the unit is placed on the map of the tile selected. If there is a city on the selected tile, the unit is placed inside the city
  * Cancel button to close the frame. OK is assumed with the place unit button.
* pixmap of the unit selected w/ attributes:
  * Unit Type
  * Unit Class
  * Unit ID
  * X
  * Y
  * Native X
  * Native Y
  * Home City (unhomed or the name of the city)
  * Inside City (name of the city the unit is presently in)
  * Move Points
  * Fuel
  * Hit Points
  * Veteran Level
  * Name
  * Has Moved (T/F) - e.g. 0 MPs
  * Done Moving (T/F) - e.g. >0 MPs, but not pending orders
  * Sentry or Fortified
* Edit button next to Home City, Inside City, MPs, Fuel, HPs, Vet, Name, Done Moving, Sentry or Fortified.
  * Home City opens a frame to the right with a list of the cities for the selected nation. You pick the one you want and click OK to apply or Cancel.
  * Inside City opens a frame to the right with a list of the cities for the selected nation. You pick the ones you want and click OK to apply or Cancel. The unit's coordinates are changed and is moved w/ OK.
  * MPs opens a frame to the right with a spinner to change the value of moves available to the unit. OK to apply or cancel.
  * Fuel opens a frame to the right with a spinner to change the value of fuel available to the unit. OK to apply or cancel.
  * HPs opens a frame to the right with a spinner to change the value of hit points available to the unit. OK to apply or cancel.
  * Vet Level opens a frame to the right with a spinner to change the value of vet level available to the unit. OK to apply or cancel.
  * Name opens a frame to the right with a text box to change the name of the unit. OK to apply or cancel.
  * Done Moving opens a frame to the right with a check box. OK to apply or cancel.
  * Sentry/Fortified opens a frame to the right with a option group to pick either sentry or foritfy. OK to apply or cancel.

**Note**: Has Moved is always a checkbox, but is read only. Its value is derived from the value of MPs

### 7. City Tab

* Pick City button (pick/select existing city)
* Place City button (place/create a city on a tile)
* Move City button (activated when a city is either picked or placed) -- The map "pick" cursor is activated and you can move the city to the selected tile.
* pixmap of the selected city w/ attributes:
  * Name
  * ID
  * X
  * Y
  * Native X
  * Native Y
  * Size
  * Age
  * Food Stock
  * List of City Improvements and Small Wonders
  * List of Wonders
  * Currently being produced
  * Shield Stock
* Edit buttons next to Name, Size, Age, Food, Improvements, Wonders, and Production:
  * Name opens a frame to the right with with a text box to change the city name.
  * Size opens a frame to the right with with a spinner to change the size of the city.
  * Age opens a frame to the right with with a spinner to change the age in turns of the city.
  * Food Stock opens a frame to the right with a spinner to change the amount of food in the city's granary.
  * Improvements opens a frame to the right with of available improvements and wonders in the game with check boxes next to them (present). Select the ones you want. Click OK to apply or Cancel.
  * Production opens a frame to the right with spinner for the amount of shields and then a list of all the units, improvements and wonders in the game. You can change the number of shields in the spinner. Pick an item from the list to add to the city's current production. Click OK to apply or Cancel.


### 8. Player Tab

* Add a Nation button -- opens a frame to the right
  * Select Nation option group listing all the available nations. Select one
  * Ok button to apply or Cancel.
* Delete Selected Nation -- completely removes the nation from the map w/ confirmation
* Change Selected Nation -- opens a frame to the right
  * Select Nation option group listing all the available nations. Select one
  * Ok button to apply or Cancel.

Based on the selected nation at the top, attributes are shown.

* Nation Name
* Government
* Age
* Researching
* Research Goal
* Bulbs towards researching value
* Gold in Treasury
* Tax Rate/Science Rate/Luxury Rate
* Edit buttons next to Researching, Gold, Tax Rates
  * Researching opens a frame to the right with a drop down box for current and another for goal. Similar to how we display them on the research view. Ok to apply or Cancel.
  * Gold opens a frame to the right with a spinner to change the amount of gold in the player's treasury. Ok to apply or Cancel.
  * Tax Rates opens a frame to the right with sliders for the 3 values. Ok to apply or Cancel.
* Units button -- opens a frame to the right
  * Displays a list of all units in a table
  * Close button, this is a list - nothing to change.
* Cities button -- opens a frame to the right
  * Displays a list of the names
  * Close button, this is a list - nothing to change.
* Known Advances button -- opens a frame to the right
  * A list of the available techs in the ruleset is shown with check boxes next to them.
  * Select the ones you want the nation to start the game with already discovered.
  * OK to apply or Cancel.

### 9. Game Tab

Panel showing the overall game attributes:

* is Scenario check box
* Scenario Name
* Scenario Authors
* Scenario Description
* Save Random Number check box
* Save Players check box
* Nation Start Positions check box
* Prevent new cities check box
* Saltwater flooding lakes check box
* Lock to current ruleset check box
* Edit Scenario button -- opens a frame to the right
  * Check box to change the flag for is Scenario
  * Text box to update the scenario name
  * Text box to add a list of names for authors
  * Text box to add a description
  * Ok to apply or cancel
* Edit Flags button -- opens a frame to the right
  * check boxes for random number, players, prevent new cities, saltwater and ruleset
  * OK to apply or Cancel

**Note**: Nation Start Positions is read only based on if there are any or not.

# New design

Tiles on a map are a lot like the pixels of an image. Therefore we could use inspiration from image editors. This is to some extent what Gtk does in a half-assed way.

When entering the editor, all interaction with the map should be replaced by the editor mode. Scrolling should stay the same.

I see a series of tools that would have different effect on the map:
* A query tool to query tile features
* A selection tool to select tiles to operate on
* Terrain, extra, unit, ... painting tools (and erasers)
* Vision/fog of war painting
* ...

UI wise, we could have a panel with a set of buttons to choose the tool (and shortcuts), with tool detailed properties shown in a vertical panel underneath. Very much like Gimp does it. We could also go Krita/Inkscape and separate the toolbar from the properties, but I don't see a clear advantage to doing this.

Detailed properties are IMO an extended goal for the first version.

## PR's

This is how I'd try to work on this.

1. [ ] Toggle editor mode on and off with a shortcut. Notifies the server. Map interaction is turned off in editor mode.
2. [ ] Hide annoying panels in edit mode.
3. [ ] Add a boring panel spanning the whole height on the left of the screen, showing tile coordinates when you click on the map (similar to the citydlg).
4. [ ] Add setting map labels to the edit panel. Just a single text box, clearing it removes the label.
5. [ ] Add buttons at the top of the panel to toggle between info mode and terrain paint mode. Use a QStackedWidget to switch the contents of the bottom part.
6. [ ] In terrain paint mode, show the list of terrains in the bottom part.
7. [ ] Implement painting terrain on the map.
8. [ ] Repeat for tile extras.

At this stage we already have a fairly complete map editor! I would consider this a success. Of course it's not a full scenario editor yet.

### Mock Up

Here is a mock up of what a side bar that emulates the toolbox in Gimp would look for us. On the left at the top is the nation selector to set the focus on the map. Below is a set of tools as described above. Below the tools is a common property editor section that will change depending on what tool is selected and what being done on the map. The List Selector to to the right would expand/collapse as needed when a tool or property needs you to pick from a list of things (tiles, cities, nations, improvements, etc)

![image](https://github.com/user-attachments/assets/e1391f2d-46cc-4068-9e9e-05ce3c385688)

![image](https://github.com/user-attachments/assets/4bb75906-ccea-485c-bfc0-172f304515df)
https://design.penpot.app/#/view?file-id=691a0b25-fa20-8057-8005-cd7efabda358&page-id=691a0b25-fa20-8057-8005-cd7efabda359&section=interactions&index=0&share-id=691a0b25-fa20-8057-8005-cda2c3368edf