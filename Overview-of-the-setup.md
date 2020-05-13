# Debug Renderers Overview
## How it works
DebugRenderers uses [Mixins](https://github.com/SpongePowered/Mixin) to add hooks into the Minecraft core codebase to enable features such as the rendering and sending of debug information
## How the debug utilities are implemented.
Most of the Minecraft debug utilities are completely disabled on released builds of the game and can only be enabled with a modified server and client. On the client, most of the visual representations of the debug information are not rendered, but the code for handling the packets and tracking the data client-side are still implemented, while the calls to render them, and the informational packets are disabled.
## Basic networking overview
The debug information is not sent using completely custom packets, they are simply sent on [Plugin](https://dinnerbone.com/blog/2012/01/13/minecraft-plugin-channels-messaging/) [Channels](https://dinnerbone.com/blog/2012/01/13/faq-about-plugin-channels/) (Those are two separate links). This allows a server sending the debug information to be compatible with clients that do not support it, or vise-versa. The list of the channels used is as follows
|Channel name|Description|
|--|--|
|`minecraft:debug/paths`|Pathfinding information used for debugging|
|`minecraft:debug/neighbors_update`|Sent for every block update and contains the location of the event|
|`minecraft:debug/caves`|Information containing sizes and locations of caves|
|`minecraft:debug/structures`|Information about the bounding boxes of structures|
|`minecraft:debug/worldgen_attempt`|Contains information relating to world generation. Notably a location, size and colour|
|`minecraft:debug/poi_ticket_count`|Updates the amount of tickets for a [POI](https://wiki.vg/POI). This packet is only used by the debug renderer to update its state.|
|`minecraft:debug/poi_added`|Notifies the client that a new POI has been added and contains the current amount of free tickets, along with the location and type.|
|`minecraft:debug/poi_removed`|Notifies the client that a POI has been removed|
|`minecraft:debug/village_sections`|Contains information about how the layout of village sections such as position.|
|`minecraft:debug/goal_selector`|Contains a list of goals for the given entity|
|`minecraft:debug/brain`|Contains information about the state of a villager's "brain", such as position, inventory and profession.|
|`minecraft:debug/bee`|Contains information regarding bees, and their interactions with hives and flowers|
|`minecraft:debug/hive`|Information about a hive block, such as type, amount of bees and honey level|
|`minecraft:debug/game_test_add_marker`|Used to display markers in the world for debugging.|
|`minecraft:debug/game_test_clear`|Clears the list of markers on the client.|
|`minecraft:debug/raids`|Contains the locations of the centers of every active raid on villages.|
### Credits
This list of packets and information was compiled through a combination of the [wiki.vg page](https://wiki.vg/Plugin_channels), and my own research into the client handler code.