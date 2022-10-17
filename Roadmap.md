# initial data structures
### Commander
since a commander can be taken prisoner, it should be treated as it's own entity.
* Name: personalize that commander a bit!
* Class: upon recruitment, a commander will gain a class!
* Fame: Commanders have fame that grows over time
* Rating: this value depends on fame
* Weight limit: this value also depends on fame
* Prisoner: false by default but a commander can be captured once all units have been defeated in his army.
### Unit (Item)
Dummy for the actual actor
* Name
* Weight
* Type
### Unit (Actor)
as they are owned y realms, this way they function best. It is much more a resources and tool than an actual entity.
* Name: each unit has a unique name
* unit type: militia, light, heavy, ranged, mounted, siege, fantastical
* armor class
* hit points
* speed
* initiative
* morale
* weight
* recruit DC
* requirements: can be multiple
* size: width and height * 50 feet
* front sides: can be multiple
* abilities: can be multiple
* actions: can be multiple
* reactions: can be multiple
### Settlement
 get placed at the start of the game and have ownership that need to be tracked.
* Name
* Description
* Feature
* Garrison
* Income
### Army
* Commander
* Movement
* collection of units
* Weight
### Army token (actor)
* Name of commander
### Resource
tradeable item
* Name
* Type
* Rarity
* Effect
### Spell
can be researched, traded and owned by realms
* Name
* Type: world or battle
* School
* Duration
* Level
* effect
* mana charged effect
### Artifact
can be created, traded and owned by realms. Generally only one exists at a time of each with exceptions (like technocracy)
* Name
* Level
* Charges
* equipped
* Effect
### Building
Buildings are upgrades to settlements. Each realm can have a certain amount of each building. Buildings are assigned to a settlement.
* Name
* Requirement
* Cost
* DC
* XP
* Effect

# character/realm sheet
Bread of it all. Owns a healthy or possibly unhealthy mix of the above and has stats and all. This is for both PC and NPC.

# hex map generation
Overworld works best as a hex map. We need to program this in somehow with different biomes and all. Each tiel is 8 miles. Also is the first of three butters ~

# tilemap generation for battles
Units use squares for size, so the battle map needs to use squares. Each tiles is 50 feet. Second of the three butters

# automated tasks for turns
Tasks and the outcome of tasks is a big driving force each turn.

# calendar and turn tracker
Seasons are a big part of the game and so are turns. Each season gets 3 turns and sometimes the turn order matters.