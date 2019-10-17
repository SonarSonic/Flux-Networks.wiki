
### Obtaining Flux
<img src="https://i.imgur.com/YA9esfj.png" width="460">

Here is the default method of converting Redstone Dust into Flux.

**Step 1:** Find some **Bedrock**.

**Step 2:** Place some **Obsidian** above it, leaving one block space in between

**Step 3:** Throw some **Redstone Dust** in the gap left by the Bedrock & Obsidian. 

**Step 4:** Left-click the **Obsidian**. The Obsidian will crush the Redstone Dust against the Bedrock and create Flux!

**There is no limit to the amount of Redstone Dust you can use, each time**

**Old Versions:** Craft Flux by dropping Redstone dust into fire.

***


### Creating a Flux Network

A basic network consists of only two blocks. A [Flux Plug](https://github.com/SonarSonic/Flux-Networks/wiki/Flux-Connectors#flux-plug) + [Flux Plug](https://github.com/SonarSonic/Flux-Networks/wiki/Flux-Connectors#flux-point) and of course blocks to send/receive energy from.

**Step 1:** Place a [Flux Plug](https://github.com/SonarSonic/Flux-Networks/wiki/Flux-Connectors#flux-plug) adjacent to a block which contains energy you want to send wirelessly.

**Step 2:** Right-click the [Flux Plug](https://github.com/SonarSonic/Flux-Networks/wiki/Flux-Connectors#flux-plug) and navigate to the [Create New Network Tab](https://github.com/SonarSonic/Flux-Networks/wiki/GUI-Tabs#create-new-network) and create a network.

**Step 3:** After creation you'll be redirected to the [Network Selection Tab](https://github.com/SonarSonic/Flux-Networks/wiki/GUI-Tabs#network-selection) screen. Here you can select the network you've just created by left-clicking.

**Step 4:** Place a [Flux Point](https://github.com/SonarSonic/Flux-Networks/wiki/Flux-Connectors#flux-point) adjacent to a block you want to receive energy wirelessly.

**Step 5:** Right-click the [Flux Point](https://github.com/SonarSonic/Flux-Networks/wiki/Flux-Connectors#flux-point) and navigate to the [Network Selection Tab](https://github.com/SonarSonic/Flux-Networks/wiki/GUI-Tabs#network-selection) and left-click the network you created earlier.

**Your Done!!** Energy should now be wirelessly transferred, you can view how much is being inputted and outputted either via the [Network Statistics Tab](https://github.com/SonarSonic/Flux-Networks/wiki/GUI-Tabs#network-statistics) or in the [Home Tab](https://github.com/SonarSonic/Flux-Networks/wiki/GUI-Tabs#home) of the [Flux Plug](https://github.com/SonarSonic/Flux-Networks/wiki/Flux-Connectors#flux-plug) and [Flux Point](https://github.com/SonarSonic/Flux-Networks/wiki/Flux-Connectors#flux-plug). If it's not being transfered yet, see [Troubleshooting](https://github.com/SonarSonic/Flux-Networks/wiki/Getting-Started#troubleshooting-no-energy-being-transferred).

***

### Troubleshooting: No Energy Being Transferred? 

1. Are the Flux Plug and Point connected to the same network? You can check in the [Network Connections Tab](https://github.com/SonarSonic/Flux-Networks/wiki/GUI-Tabs#network-connections)

2. Are they both chunk loaded? (You can enable this in the [Home Tab](https://github.com/SonarSonic/Flux-Networks/wiki/GUI-Tabs#home))

3. Is the block adjacent to the Flux Plug set to Output?

4. Is the block adjacent to the Flux Point set to Input?

5. Are the Flux Point & Plug connected to the Adjacent block? If a connection isn't rendered and you've checked 3. and 4. then the block is probably incompatible with Flux Networks or on the blacklist.
