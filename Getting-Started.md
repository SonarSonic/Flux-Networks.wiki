### Getting Flux
Flux is the key ingredient of Flux Networks.

## Home
<img src="https://i.imgur.com/bzzcFtK.png" width="300">

**Name:** The custom name for the connection.

**Priority:** User-configurable connection priority. Higher priorities will always send/receive energy first. Flux Storage will always receive/send energy after all Plugs/Points have been used.

**Transfer Limit:** User-configurable limit for energy transfer per tick. When enabled the connection will only send/receive energy up to this limit. Setting it to 0 will stop any transfer from occurring.

**Buffer:** The buffer is an internal energy storage which stores one ticks worth of energy. This helps with making Flux Networks more server friendly and enables features such as 'priority' to be used. Typically the buffer will be empty as the energy will be used on the same tick it's received. If energy is stored in the buffer this normally means the network has an excess of power, this buffer will decrease when the network requires energy again.

**Surge Mode:** When enabled this will bypass the 'priority' ensure this connection will receive/send energy first. This is useful to active when a certain machine is short of energy, or if it serves a very important function.

**Disable Limit:** When enabled this will bypass the 'transfer limit' and allow this connection to receive/send an unlimited amount of energy during each tick.

**Chunk Loading:** When enabled the connection will keep 1 chunk loaded. (This can be disabled in the config)

***
## Network Selection
<img src="https://i.imgur.com/rZPfxth.png" width="300">

**Connecting:** Left-click a network to connect to it. The currently selected network will be brighter and will share the color of the box surrounding the GUI.

**Encrypted Networks:** Networks displayed with a small padlock are encrypted and will require a password to connect to. When left-clicked a pop-up will appear where the password can be entered.

***
## Wireless Charging
<img src="https://i.imgur.com/MgAnfdF.png" width="300">

**Wireless Charging will only function when your network has a Flux Controller!**

**Chargeable Inventories:** Armor Slots, Baubles, Main Inventory*, Hotbar Slots, Left Hand, Right Hand

**Activating:** Right-click on an Inventory type to enable wireless charging on it, when you're happy with your selections hit Apply to save them! And ensure the Enable Wireless switch is on!

*_In the latest versions of the mod Main Inventory is disabled, as this causes a lot of overhead, and in most cases isn't necessary_

***
## Network Connections
<img src="https://i.imgur.com/jenTSj1.png" width="300">

**Editing Settings:** Left-click any connection to edit it's settings wirelessly, this will open a pop-up with all the same settings as the 'Home' tab. 

**Batch Editing:** Right-click multiple connections and press the small 'Edit Selected' button. This will open another pop-up but this one also has check-boxes which can be used to decide which settings you wish to change on all selected connections. (Some settings may not be available when editing in this way).

**Sorting:** Currently there is only one option 'Smart' this will sort the connections by type (Flux Controller, Flux Point, Flux Plug, Flux Storage) and also by priority.

**Transfer:** Each connections will show transfer data for the last tick. Points will show energy outputted from the network, Plugs will show energy inputted and Storage will show the change in energy stored.

***
## Create New Network
<img src="https://i.imgur.com/TbkFZi9.png" width="300">



**Name:** Choose a name for your network.

**Security Setting:** Choose between the following settings
* Encrypted: Requires a Password, anyone with the password can connect.
* Public: No Password Required, anyone can connect.

**Energy Type:** Choose which Energy Type you wish energy measurements to be display in. This has no effect over which Energy Types you will be allowed to use.

**Color:** Choose a color to identify your network by. You can also input a custom color by right clicking any of the colors provided and then entering a HEX key. You can see a preview of how your network will appear at the bottom of the page.

When you're happy press the **Create** button.