# **Mine-X-Farm-Regen Wiki**
Regenerate All Ores , Ore Blocks And Wood With Custom Delay , Drop , Regions

## **Information**
Mine X Farm Regen Allows You To Easily Set Up Areas Where Blocks Regenerate After Being Broken.   
You Have Complete Control Over What Blocks To Regen And Their Delays.  
This Plugin Needs No Dependencies And Is Verified To Work On 1.17-1.19. 
  
## **Download**
Current Version ➡️ ``Mine Farm Regen 4.1.2``   
Spigot ➡️ [Download](https://www.spigotmc.org/resources/mine-x-farm-regen%E2%9B%8F%EF%B8%8F-1-12-1-19.107060/)
  

## **Installation**
Download The Plugin And Upload It To The Plugins Folder And Restart Your Server  
This Plugin Will Only Work On Versions 1.17 -> 1.19.3 
   

## **Regions**
Regions Are Cuboidal Boxes Which Are Created Between Selected Pos1 and Pos2  
Only The Blocks Inside These Cuboidal Boxes Will Be Regenerated.  

### **Creating A Region**.  
**Method 1**
Using Regen Wand
+ Run Command ``/regen wand`` To Get Stone Axe Named Regen Wand 
+ Left Click A Block To Set Co-ordinates Of The Block As Pos1
+ Right Click A Block To Set Co-ordinates Of The Block As Pos2
+ Run Command ``/regen create (1-9)`` To Create A Region  
      
**Method 2**
Using Regen Command
+ Run Command ``/regen pos1`` To Make Player Co-ordinates As Pos1
+ Run Command ``/regen pos2`` To Make Player Co-ordinates As Pos2
+ Run Command ``/regen create (1-9)`` To Create A Region

**Method 3**
Using Regen GUI
+ Run Command ``/regen pos1`` To Make Player Co-ordinates As Pos1
+ Run Command ``/regen pos2`` To Make Player Co-ordinates As Pos2
+ Run Command ``/regen GUI`` To Open Regen GUI
+ Click On ``Create Regen`` To Open Regen Create GUI
+ Click On The Region Number You Want Your Region Created

### **Deleting A Region**.  
**Method 1**
+ Run Command ``/regen delete (1-9)`` To Delete Region

**Method 2**
+ Run Command ``/regen GUI`` To Open Regen GUI
+ Click On ``Delete Regen`` To Open Regen Delete GUI
+ Click On The Region Number You Want Your Region Deleted

## **Supported Blocks**
+ Ores  
 Coal Ore, Iron Ore, Gold Ore, Diamond Ore, Redstone Ore, Lapis Lazuli Ore, Emerald Ore, Deepslate Coal Ore, Deepslate Iron Ore, Deepslate Gold Ore, Deepslate Diamond Ore, Deepslate Redstone Ore, Deepslate Lapis Lazuli Ore, Deepslate Emerald Ore , Ancient Debris and Nether Quartz Ore.  
+ Blocks  
 Coal Block, Iron Block, Gold Block, Diamond Block, Redstone Block, Lapis Block, Emerald Block, Netherite Block , Stone, Deepslate.  
+ Woods  
 Oak, Spruce, Birch, Jungle, Acacia, Dark Oak, Crimson Stem , Warped Stem.  
+ Farm  
 Wheat, Carrot, Beetroot, Melon, Potato, Pumpkin, Sugarcane, Cactus, Bamboo, Kelp.  
+ Others  
 Exposed Copper, Weathered Copper, Oxidized Copper, Waxed Exposed Copper, Waxed Weathered Copper, Waxed Oxidized Copper , Stone , DeepSlate 


## **Particles / Region Visualizer**
+ Particle Is Decorative And Has Nothing To Do With Plugin Working
+ Particles Don't Work If Regen Is In A Straight Line
+ Particles Are Generated Until Its Volume Reaches 1.5k
+ Particles May Cause Lag To The Player
+ Particles Is Visible Only To Player Who Made Selection

## Other Commands
+ ``/regen wand`` -> Gives Regen Wand
+ ``/regen reload`` -> Reloads The Plugin
+ ``/regen regions reload`` -> Reloads Region.yml
+ ``/regen help`` -> Shows Available Commands
+ ``/regen version`` -> Shows Plugin Version
+ ``/regen particle [on/off]`` -> Turns On/Off Particles
+ ``/regen gui`` -> Open Edit GUI 
+ ``/regen edit`` -> Open Regen Edit GUI

## Editing Ingame
### Regen GUI
+ ``Regen On / Off`` Regeneration On / OFF
+ ``Regen Create / Delete`` Create And Delete Regions Using GUI
+ ``Regen Wand`` Gives You Regen Wand
+ `` Regen Reload`` Reloads Plugin YML File

### Regen Edit
+ Per Block ``Custom Xp`` Set Block Xp Drop    
+ Per Block ``Custom Delay`` Set Regen Delay  
+ Per Block ``Custom Drop Amount`` Set Drop Amount    
+ Per Block ``Enable Or Disable`` Enable Or Diasble Regeneration   
+ Per Block ``Custom Drop Item`` Drop Any Minecraft Item  
 
## Custom Drops
+ You Can Drop Any Items 
+ Item Format Rules
  + All Letter In UpperCase
  + Spaces Should Be Denoted By Underscore
+ Example: DIAMOND_SWORD 

## Permission Nodes
+ ``regen.reload``    -> Allow To Reload The Plugins
+ ``regen.toggle``    -> Allow To Turn On / Off Block Regeneration  
+ ``regen.positions`` -> Allow To Select Pos1 And Pos2  
+ ``regen.create``    -> Allow To Create New Regions  
+ ``regen.delete``    -> Allow To Delete Existing Regions  
+ ``regen.regions``   -> Allow To Reload Regions  
+ ``regen.gui``       -> Allow To Open Regen GUI  
+ ``regen.wand``      -> Allows To Get Wand  
+ ``regen.edit``      -> Allows To Open Edit GUI   
+ ``regen.particle``      -> Allows To Access All Features Of Regen Visualizer


## Editing The Config File
``Block_Regen: true`` Regeneration On / OFF  
``Farm_Protect: true`` Protection Of Crop Damage By Player Or Entity By Jumping On / OFF 
``Particle: true`` Region Visualizer On / Off 
``Regen_As_Seed: true`` Regenerates Crop As Seed
``Crop_Drop_XP: true`` Crops Will Drop Xp
  
``World: world`` Name Of Your World You Want Blocks To Regenerate  
``prefix: §f[§eRegen§f]`` The Prefix In Chat Messages. Use ``§`` For Colour Coding  

``Block_Name:`` Name Of The Supported Blocks To Regenerate   
    ``Enabled: true`` Enable Per Block Regen    
    ``Amount: 1`` Number of Drops  
    ``Delay: 20`` Delay Of Regeneration In Seconds   
    ``XP: 10`` Experience Drops As Points Not Level    
    ``Drop:`` Custom Drop Refer Drop Edit Section     






