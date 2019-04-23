
**vehicle_types.xml**

Contains a list of ground vehicles and aircraft used by X-Com, Aliens, Civilians, Governments and other Organizations. It defines every attributes that is relevant for a vehicle.

# **vehicle_types**
**entry**

List of available attributes as defined below: 

**key**

value: `STRING`

Used to identify its internal name, its basically the actual actor name 

Example:

```
    <key>VEHICLETYPE_AIRTAXI</key>
```

**manufacturer**

value: `STRING`

Defines which organization produces this vehicle. 

**type**

value/enum: `Road` `ATV` `Flying` `UFO`

defines what type of vehicle it is, `Road` limits the vehicle to streets, `ATV` gives it a all-terrain-vehicle capabilities the provided OpenApoc options lets the user change the Wolfhound and Griffon to ATV. `Flying` makes the vehicle a aircraft which is used as default value. `UFO` gives the vehicle a saucer movement behavior and perhaps upon destruction it gives score to the X-Com org

**name**

value: `STRING` 

Defines the actor name which shows in-game and perhaps in UFOpedia too.

**health**

value: `INTEGER` 

Defines how much health this vehicle has.

**weight**

value: `INTEGER`

Defines how heavy this vehicle is, it is unknown what effect it has. Perhaps it affects its vehicle speed (heavier vehicles are slower, lighter vehicles are faster)

**score**

value: `INTEGER`

Unknown, perhaps used by `UFO` vehicles only? 

**image_offset**

value/vector2: `x` `y`

perhaps used for UFOpedia?

**armour**

It is a list of entry which accepts two values: `key` and `value`. It defines how much armor protection this vehicle has. 

key: `Top Bottom Front Rear Left Right`

value: `Integer`

Example:
```      
    <armour>
        <entry>
          <key>Top</key>
          <value>32</value>
        </entry>
        ...
    </armour>
```
**passengers**

value: `Integer`

Defines how many passengers the vehicle can carry.

**aggressiveness**

value: `Integer`

Unknown, perhaps how aggressive this vehicle acts. AI dependent? 

**icon**

value: `Filepath`

Perhaps used for UFO/Vehicle tab in cityscape

**equipment_screen**

value: `Filepath`

Used for UFOPedia in equipment screen, Apocalypse uses mainly Grid renders of the vehicle.

**mapIconType**

value/enum: `SmallCircle`

Used for cityscape map view, it defines how the vehicle "radar icon" looks like.


**height**

value: `integer`

Unknown, maybe for collision checks with projectiles?

**equipment_layout_slots**

value: list of `entry`

entry/type (enum): `VehicleWeapon` `VehicleEngine` `VehicleGeneral`

entry/align_x (enum): `Left` `Right` `Centre`

entry/align_y (enum): `Top` `Bottom` `Centre`

entry/bounds/p0 (vector2): `x` `y`

entry/bounds/p1 (vector2): `x` `y`

Defines how big and how many slots it has available for equipment such as weapons, engines and other miscellaneous equipment. A vehicle with no engine won't be able to drive and when it has no weapons then it cannot fire at all. It is unknown how OpenApoc handles vehicles with more than 3 weapons.

example:

```
      <equipment_layout_slots>
        <entry>
          <type>VehicleWeapon</type>
          <align_x>Centre</align_x>
          <bounds>
            <p0>
              <x>5</x>
              <y>1</y>
            </p0>
            <p1>
              <x>6</x>
              <y>4</y>
            </p1>
          </bounds>
        </entry>
        <entry>
          <type>VehicleWeapon</type>
          <align_x>Centre</align_x>
          <bounds>
            <p0>
              <x>10</x>
              <y>1</y>
            </p0>
            <p1>
              <x>11</x>
              <y>4</y>
            </p1>
          </bounds>
        </entry>
       ...
      </equipment_layout_slots>
```

**initial_equipment_list**

value: list of `entry`

entry/first (vector2): `x` `y`

entry/second (equipment ID): `string`

Defines with what kind of equipment it starts out with when the player or a organization purchases one. It can only use equipment and place at its slot when it is appropriate for its type and it doesn't exceed the grid size as defined by `equipment_layout_slots`

Example:
```
      <initial_equipment_list>
        <entry>
          <first>
            <x>5</x>
            <y>1</y>
          </first>
          <second>VEQUIPMENTTYPE_BOLTER_4000_LASER_GUN</second>
        </entry>
        ...
       </initial_equipment_list>
```

