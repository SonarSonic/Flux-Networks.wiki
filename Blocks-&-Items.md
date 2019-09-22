**Blocks:**


***

![](http://i.imgur.com/FnYKuhU.png)

**Flux Plug:** 

* The Flux Plug is used to **ADD** energy to a Flux Network. 
* It can receive energy from every sides. 

***

![](http://i.imgur.com/WVMGmU5.png)

**Flux Point:** 

* The Flux Point is used to **REMOVE** energy to a Flux Network. 
* It can transfer energy to connected tiles every sides.
* When transfers GTEU, only 1A every sides at most.

***

![](http://i.imgur.com/WVMGmU5.png)

**Flux Controller:** 

* The Flux Controller is used to **MANAGE** a Flux Network (deprecated). 
* The Flux Controller is used to charge network members' inventory wirelessly.

**Flux Configurator:**

* The Configurator is used to copy/paste configurations of flux points/plugs/controllers/storages.

**Admin Configurator:**

* Shift Click to get super permission of all networks.

**Outdated Content**
* A Flux Controller is not required for a network to function but it provides useful additional functions
* The controller has four main functions detailed below.

**Send/Receive Mode:** The send and receive modes are used to order senders and receivers by priority

* **Default:** Sender and Receivers remain **unsorted**
* **Largest First:** The Sender/Receiver with **highest priority** will be used first
* **Smallest First:** The Sender/Receiver with **lowest priority** will be used first

***

**Transfer Mode:** The transfer mode is used to decides how energy is transferred from senders to receivers, all transfer modes respect priority sorting but some do not respect transfer limits.

* **No Transfer:** Default transfer, energy is sent respecting transfer limits. However, energy is not evenly distributed.
* **Even Distribution:** The controller will attempt to ensure all receivers receive an **equal amount of energy**.
* **Surge:** Currently not implemented, therefore it is The same as 'No Transfer' at the moment.
* **Hyper Surge:** The same as 'No Transfer' but energy is transferred at **4x the normal rate**. However, transfer limit is not respected. 
* **God Mode:** The same as 'No Transfer' but energy is transferred at **10x the normal rate**. However, transfer limit is not respected. 

***

**Transmitter Mode:** Configures how player inventories are charged. 

* **Off:** No inventories will be charged.
* **On:** Charges all items in every shared users inventory. 
* **Hotbar Only:** Charges all items in every shared users hotbar. 
* **Held Item Only:** Charges every shared users currently held item.
