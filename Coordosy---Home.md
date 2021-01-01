# Coordosy

Coordosy is a Client-Side Minecraft Modification, which is able to track another Player also using Coordosy.
It sends data to an API-Server. There will be a Web interface where you can see your Position relative to other Players using this Mod.
The Mod is currently not released, it's a Work in Progress.

##  Requirements
* Minecraft: > 1.15
* Forge: > 35

##  Installation
Just Copy the Coordosy.jar in your .minecraft/mods Folder

## Configuration
The mod will generate a Configuration File locate in your .minecraft/config Folder after Minecraft is launched with Coordosy installed. 
You can change this Configuration, while Minecraft is running. The mod will register the Changes that were made.

### Configuration-File (coordosy-client.toml)

    [coordosy]
	#General
	[coordosy.general]
		#Range: > 25
		boundingBoxExp = 50
		apiEndpoint = "http://coordosy-api.ixtomix.codes/"
		aggressiveMode = true
		#Range: 100 > 10
		rqTicks = 200000

	#Multiplayer
	[coordosy.multiplayer]
		mpGroupId = "xyz"


***

### Config-Explanation

#### boundingBoxExp 
That Option describes how far this Mod should look for other ClientPlayerEntitys around your Player. It must be over 25 Blocks. That will work only if Aggressive Mode is enabled.

#### apiEndpoint 
That Option defines the API-Endpoint. If no one told you to change that, you shouldn't touch this.

#### aggressiveMode
If aggressiveMode is enabled, Coordosy will scan for other Players, locally. If it's disabled the Mod will only send your Data to the API-Server. On this, it will get synced with the other Players using the Mod.

#### rqTicks
This describes how many Ticks Coordosy should wait, between Request (Sending Data to the Server)

#### myGroupId
In this field, you need to put a GroupID. This GroupId needs to be requested from me, currently.

