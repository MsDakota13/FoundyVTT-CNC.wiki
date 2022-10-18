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
* improvements: can be multiple
### Settlement (Item)
Dummy information for in inventory to calculate certain thing and reference quickly
* Name
* Description
* Feature
* Garrison
* Income
### Settlement (Actor)
Get placed at the start of the game and have ownership that need to be tracked.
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
## Sheet itself

## Races (actor)
These are meant as references in game and for custom races you add yourself.
* Name
* Description
* Attribute score increases
* Abilities
* Units (placeholder ones)

## Governments

# hex map automation
Overworld works best as a hex map. Automation like movement should be included. Also references to who owns which tiles and what is in said tile

# tilemap generation for battles
Units use squares for size, so the battle map needs to use squares. Each tiles is 50 feet. 
### Generator actor
* has a collection of map items
* allows parameters to be set for requirements of the map. Think size, biome, features
* generate button which just picks the map you then can use as battle map

### BattleMap item
* contains image of map
* parameters like biome, size, features

# automated tasks for turns
Tasks and the outcome of tasks is a big driving force each turn.
* Group major NPC factions together
* Group minor NPC factions together
* End turn button
* Automated roll table for levy tax collecting (see raiding)
* steal DC calculation depending on defences and level difference
* table to determine what get's stolen during Raiding
* Select building you wanna construct before rolling to auto resolve into success or fail
* exploration table for result. If DC is higher than rolled check, exploration yields nothing
* repair check against building dc
* Raise defences (check chapter 7) ~ Requires discussion
* Tasks left tracker
* Commander trainer
* Training section on units?
* Select artifact you wanna try making for DC
* Recruiting probably has to remain manual due to the fact it would use three different stats depending on the situation > need to be looked into
* Select spell level you wanna research before rolling
* intelligence table for what you'll learn
* intelligence dc table for the level of detail
* Influence DC depending on level difference. Outcome can be determined by person initiating the roll
* Negotiation skill is a one vs one kinda roll, somehow automate this. Only the initiator has to use a task slot
* negotiation for speech kinda deal (always DC15)
* Sabotage difficulty based on level difference and passive scouting and passive intelligence of opposing part
* Sabotage outcome table
* Sabotage length table
* Trade check for trade route automation check misc
* Purchase check and table > requires homeruling and discussion potentially as not described how this is handled beyond it being an option
* Hiring mercenaries against recruit DC using trade

# calendar and turn tracker
Seasons are a big part of the game and so are turns. Each season gets 3 turns and sometimes the turn order matters.
* Turn tracker that shows order
* Turn tracker that shows when seasons change
* Turn tracker that shows when year ends
* Popup when season changes
* Group major NPC factions together
* Group minor NPC factions together

# misc
* trade route automation so that the trade check cna be automated