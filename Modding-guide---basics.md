# Modding guide - basics
Here it will provide some basic in what you need to know to make your own OpenApoc mods. The engine uses mainly .xml for everything data related such as weapons, vehicles, maps, savegames and so on. The ./data folder is used to store such information and is also used for mods. gamestate_common is a zip file which has all the X-Com Apocalypse related stuff saved however the .xml files are nigh impossible to read as is so you need a program like xml_pp to make it easier to read. Since I am using Linux I won't be able to provide information for Windows user how they should do it so I hope other people will be able to fill this gap. 

Anyway, we will now trying to make our first mod which will add a new weapon with some edited graphics

### The first step
1. Go inside the data folder and create a folder with whatever name you want for example `mymod` now go inside your mod folder and create another folder called `gamestate` it will be needed for later. 
1. Now you need to create a file called `gamestate.xml` which is placed at the root of your mod folder, paste these lines in your newly created xml file
```
<?xml version="1.0" encoding="UTF-8"?>
<gamestate>
  <xi:include href="agent_equipment.xml" xmlns:xi="http://www.w3.org/2001/XInclude"></xi:include>
  <xi:include href="economy.xml" xmlns:xi="http://www.w3.org/2001/XInclude"></xi:include>
  <initial_base_agent_equipment>
    <entry>
      <key>AEQUIPMENTTYPE_MARSEC_M4000_GUN_CLIP</key>
      <value>720</value>
    </entry>
    <entry>
      <key>AEQUIPMENTTYPE_MARSEC_M4000_MACHINE_GUN</key>
      <value>10</value>
    </entry>
  </initial_base_agent_equipment>
</gamestate>

``` 
1. Now you may ask what the fuck all these lines are? Well I will go with you step by step. The first line denoted by a `<?` and ends with `?>` is a special one and for you not much of interest except that it tells on other programs what version of XML it is. 
1. Then there is the next block called `<gamestate>` this one is special and it holds all the attributes and values that is relevant for `gamestate` as you can see it ends last called `</gamestate>` which means this block is done and there is nothing else for OpenApoc to parse information. 
1. Now to the next line that begins with  `<xi:include` this one tells OpenApoc it should include these files when reading your mod which is another .xml file that contains other stuff. 
1. Now to the interesting part there is another block called `<initial_base_agent_equipment>` as it name implies it holds values which your organization `ORG_XCOM` starts out with but its not the complete list how comes? Well there is 2 sort of blocks that OpenApoc deals it one type is that it appends information the other type it replaces information, with `<initial_base_agent_equipment>` case it appends information that is equipment for your agents to use. It accepts a list of `entry` which hold 2 variables the first one is the `key` variable and the other one is the `value` variable. The `key` variable in this case means it holds a string of the actor ID name not its in-game name which are 2 different things, the `value` variable holds a specific quantity of a item, for ammunition it is the amount of its bullet count for the rest its just the item itself. The MG000 mag holds 36 rounds of ammo that means the value `720` is divided by 36 which gives the X-COM base 20 mags of M4000 ammo and 10 M4000 machine guns. 
1. We are done with parsing this block so to speak the rest just ends up with `</BLOCK>` such as `</entry>` for the `  <initial_base_agent_equipment>` block and so on. 

### The second step
1. Now we need to create another file called agent_equipment.xml Paste these lines in your file and I will explain to you what most of the block means. 
```
 <entry>
    <key>AEQUIPMENTTYPE_MARSEC_M4000_GUN_CLIP</key>
    <value>
      <type>Ammo</type>
      <id>AEQUIPMENTTYPE_MARSEC_M4000_GUN_CLIP</id>
      <name>Marsec M4000 Gun Clip</name>
      <weight>1</weight>
      <held_image_pack>BATTLEUNITIMAGEPACK_item8</held_image_pack>
      <dropped_sprite>PCK:xcom3/tacdata/gameobj.pck:xcom3/tacdata/gameobj.tab:8</dropped_sprite>
      <dropped_offset>
        <x>23</x>
        <y>34</y>
      </dropped_offset>
      <dropped_shadow_sprite>PCKSHADOW:xcom3/tacdata/oshadow.pck:xcom3/tacdata/oshadow.tab:8</dropped_shadow_sprite>
      <shadow_offset>
        <x>23</x>
        <y>6</y>
      </shadow_offset>
      <equipscreen_sprite>PCK:xcom3/ufodata/pequip.pck:xcom3/ufodata/pequip.tab:8:xcom3/tacdata/tactical.pal</equipscreen_sprite>
      <equipscreen_size>
        <x>1</x>
        <y>1</y>
      </equipscreen_size>
      <manufacturer>ORG_MARSEC</manufacturer>
      <store_space>5</store_space>
      <armor>30</armor>
      <research_dependency>
        <type>All</type>
      </research_dependency>
      <weapon_types>
        <entry>AEQUIPMENTTYPE_MARSEC_M4000_MACHINE_GUN</entry>
      </weapon_types>
      <max_ammo>36</max_ammo>
      <rechargeTB>36</rechargeTB>
      <speed>22</speed>
      <projectile_sprites>
        <entry>bulletsprites/battle/24.png</entry>
        <entry>bulletsprites/battle/00.png</entry>
        <entry>bulletsprites/battle/01.png</entry>
        <entry>bulletsprites/battle/01.png</entry>
        <entry>bulletsprites/battle/02.png</entry>
        <entry>bulletsprites/battle/03.png</entry>
        <entry>bulletsprites/battle/04.png</entry>
        <entry>bulletsprites/battle/05.png</entry>
        <entry>bulletsprites/battle/06.png</entry>
        <entry>bulletsprites/battle/07.png</entry>
        <entry>bulletsprites/battle/08.png</entry>
        <entry>bulletsprites/battle/09.png</entry>
        <entry>bulletsprites/battle/09.png</entry>
        <entry>
        </entry>
        <entry>bulletsprites/battle/09.png</entry>
        <entry>
        </entry>
        <entry>bulletsprites/battle/09.png</entry>
        <entry>
        </entry>
        <entry>bulletsprites/battle/09.png</entry>
        <entry>
        </entry>
        <entry>
        </entry>
        <entry>bulletsprites/battle/09.png</entry>
        <entry>
        </entry>
        <entry>
        </entry>
        <entry>bulletsprites/battle/09.png</entry>
      </projectile_sprites>
      <damage>21</damage>
      <accuracy>30</accuracy>
      <fire_delay>48</fire_delay>
      <tail_size>25</tail_size>
      <range>900</range>
      <ttl>2700</ttl>
      <explosion_graphic>DOODAD_21_AP</explosion_graphic>
      <fire_sfx>RAWSOUND:xcom3/rawsound/tactical/weapons/bullet1.raw:22050</fire_sfx>
      <impact_sfx>RAWSOUND:xcom3/rawsound/tactical/weapons/bullet2.raw:22050</impact_sfx>
      <damage_type>DAMAGETYPE_ARMOR_PIERCING</damage_type>
      <trigger_type>Timed</trigger_type>
    </value>
  </entry>
  <!-- MACHINE GUN -->
  <entry>
    <key>AEQUIPMENTTYPE_MARSEC_M4000_MACHINE_GUN</key>
    <value>
      <type>Weapon</type>
      <id>AEQUIPMENTTYPE_MARSEC_M4000_MACHINE_GUN</id>
      <name>Marsec M4000 Machine Gun</name>
      <weight>7</weight>
      <held_image_pack>BATTLEUNITIMAGEPACK_item7</held_image_pack>
      <dropped_sprite>PCK:xcom3/tacdata/gameobj.pck:xcom3/tacdata/gameobj.tab:7</dropped_sprite>
      <dropped_offset>
        <x>23</x>
        <y>34</y>
      </dropped_offset>
      <dropped_shadow_sprite>PCKSHADOW:xcom3/tacdata/oshadow.pck:xcom3/tacdata/oshadow.tab:7</dropped_shadow_sprite>
      <shadow_offset>
        <x>23</x>
        <y>6</y>
      </shadow_offset>
      <equipscreen_sprite>PCK:xcom3/ufodata/pequip.pck:xcom3/ufodata/pequip.tab:7:xcom3/tacdata/tactical.pal</equipscreen_sprite>
      <equipscreen_size>
        <x>2</x>
        <y>4</y>
      </equipscreen_size>
      <manufacturer>ORG_MARSEC</manufacturer>
      <store_space>15</store_space>
      <armor>50</armor>
      <score>2</score>
      <research_dependency>
        <type>All</type>
      </research_dependency>
      <two_handed>true</two_handed>
    </value>
  </entry>
```
As you can see there is quite a few variables to look for but if you limit yourself to a few blocks then it is not that overwhelming. Instead of making a detailed description I will keep it brief this time.  

1. `<entry> <key>AEQUIPMENTTYPE_MARSEC_M4000_GUN_CLIP</key> ...</entry>` The name of this whole entry block
1. `<value> ...` actual block start
1. `<type>Ammo</type>` what type it is, in this case it is now a ammo block so it will use only those variables from ammo. 
1. `<id>AEQUIPMENTTYPE_MARSEC_M4000_GUN_CLIP</id>` should have the same string as its first key value.
1. `<name>Marsec M4000 Gun Clip</name>` the name entry used in-game and in UFOpedia
1. `<weight>1</weight>` the weight it has when it is carried by agents
1. `<equipscreen_size> <x>1</x> <y>1</y>` how much grid space it takes on agent inventory
1. `<manufacturer>ORG_MARSEC</manufacturer>` which organization produces this? The other 2 variable is stored at economy.xml
1. `<store_space>5</store_space>` how much storage space it takes on base
1. `<weapon_types> <entry>AEQUIPMENTTYPE_MARSEC_M4000_MACHINE_GUN</entry> </weapon_types>` for what weapon this ammo can be loaded into
1. `<max_ammo>36</max_ammo>` the maximum round a ammo can have
1. `<speed>22</speed>` projectile speed
1. `<damage>21</damage>` projectile damage
1. `<fire_delay>48</fire_delay>` fire rate, (in tics?) higher value makes it slower, lower value makes it faster
1. That should define the essentials you need to know when defining a ammo, tweak around with it for whatever ammo type you have in mind. For the weapon it has less variables and some of them have the same variable name which means it has the same effect if you would change those values in the weapon.
1. Once you have made your changes which should be in `yourmod/gamestate/agent_equipment.xml` you will be able to see it soon. If you don't change the first two variable `<key>` and `<id>` it will change the weapon itself from `gamestate_common` but since we want to create a new weapon and ammo you have to do that.
1. Now we will move on to creating custom graphic by default OpenApoc will use the one from XCOM.BIN/XCOM.ISO or whatever XCOM iso you have added under ./data . 
1. Create 1 folder called `image` 
1. Now create 2 images the first one called weapon.png with the resolution 28x65 (resolution of M4000 machine gun) and another one called ammo.png with the resolution 18x16 (resolution of M4000 mag) 
1. Once you have created your 2 graphics with whatever image editor you have we need to edit 1 variable from the 2 actors which is called `<equipscreen_sprite>` for the ammo the path should look like this `yourmod/image/ammo.png` and for the weapon it is this `yourmod/image/weapon.png`, OpenApoc supports loading png files so it will be alright, just stick with the resolution so that it doesn't look bigger as it actually is. 
1. That's it you created a new weapon and you can save the file 

### Getting the mod to load
1. Now we will need to get a bit dirtier there is 2 path for this, one is editing the source code and the second is calling a lua command in any case we would need to zip up the mod first which should be called `yourmod.common` 

1. (A, lua) create a new file called `mod_loader.lua` inside `/data/scripts` and open it up then write to it `OpenApoc.GameState.loadGame('data/yourmod_common')
1. Once its saved the mod should theoretically load but I haven't tested this method myself yet.

1. (B, editing source code) go to `game/ui/general` and there is a file called difficultymenu.cpp
1. There is a function named `std::shared_future<void> loadGame(const UString &path, sp<GameState> state)` scroll down to it
1. As you can see there is 2 `if` conditions copy the whole first `if` block TILL `}` and paste it AFTER the 2 other `if` conditions.
1. rename `/gamestate_common` with whatever your zipped common mod name is
1. edit the `LogError` string message too so that you can see if OpenApoc failed to load your mod or not
1. Once done save the file and recompile OpenApoc
1. Start OpenApoc and play a new game
1. Check your base agent equipment if you have done everything correctly you should see a new weapon. If not then check the log file called `openapoc_log.txt` and search if there is anything relevant to your mod and try to figure out what the error message says, if it says it failed to load your mod due to x then its probably a parsing error somewhere down the line, so you need to check for typos or missing ending block `</VARIABLE>`. If you need further help you can ask for other people at OpenApoc official [IRC](https://github.com/OpenApoc/OpenApoc#contact-us). Due to nature of IRC it can take quite a while to get response, it is normal because other people leave their IRC program running all day long so they might not be there when you ask some questions, it is advised you leave your IRC program running too as it shouldn't consume much hardware power. If you are on limited bandwidth such as a data plan then it is indeed a concern. 

