# Intro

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

