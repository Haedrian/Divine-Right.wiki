# What this is
The following document attempts to describe the intended scope of the game, and features which will be present. It is by no means a finalised document, and certain features may be added or reformed at a whim.

# The Summary
Divine Right is a single player RPG. The character has been tasked by a deity to convert the populations of a randomly-generated world. The world itself is a living world which can (and will) go on regardless of what the player does. 

The concept is of a world in which the player is just one gear of a very complicated machine which lives. NPC Characters will take decisions, wars will be waged, economies will change and improve, people will make their fortune , and the player will be in the middle of it all; deciding what exactly he or she wants to do.
If a bandit disrupts a town’s mining operations, the mayor of the town might take up arms to crush him. He might hire the player to do the task for him. The player might fail or forget and the town will collapse into economic ruin; or perhaps another adventurer would take up the mantle. Or perhaps the bandit will leave of his own volition, or die of old age, or bargain with the town. All decisions would be made by NPCs depending on their characters, and the player is no longer the centre of the game world (at least initially).

# Technical
The game will be written in C#. The user interface will be designed using XNA and represent a top-down interface. The interface is to be decoupled and may be replaced should graphical and expertise resources arise.

# Features
These features represent plans for the game. This list is not finalised. Items in orange are longer-term plans, while items in red are even-further-longer term plans. The features are in no real order, although staggered items represent improvements.

## The Physical World
* The world will be a grid of tiles, each representing a location or terrain
* The world will be generated pseudo-randomly using physics
* The land will be generated and settlements and resources will be dropped randomly
* The land and resources will be generated using physics, locations will be dropped next to resources ‘randomly’
* The land and resources will be generated using physics. Some locations will be dropped randomly and the world allowed to grow on its own volition, setting the stage for the game to begin a few thousand game years later
* (Future) A simplified set of mechanics will be used to determine character decisions in the generation
* (Even More Future) Actual game mechanics will be used to determine character decisions in the generation.
* The world will have its own climate and weather
* The climate will be generated using physics
* The climate will only change during generation
* (Even More Future) The climate may change in response to certain (large) changes to the world
* (Future) The weather will be liable to have large changes, which can cause droughts or natural disasters
* (Even More Future) The population will be smart enough to work around natural limitations like that

## The Natural and Unnatural World

* The world will also be composed of wildlife and mythical creatures
* Certain intelligent creatures will be treated as VIPs and can take world changing decisions
* Unintelligent alpha-creatures will be treated as VIPs (with a more limited decision ability) with their pack treated as dumb followers
*  (Future) Creature movement will be tracked and can attack other groups, or disrupt trade, or be treated as resources depending on the animal in question.
* (Even More Future) Undead will be present, with VIPs potentially turning into special kinds of undead depending on actions taken during a lifetime. (For instance a very greedy VIP might be punished by a deity)

## The Player Character

* The player controls a single character
* This character will have a number of skills which are improved over use
* The character can carry and use items and weapons
* The character can choose a number of ‘opinions’ (this includes their religion) which they can impose or be picked up by characters who admire them
* The character only has one life
* The character may procreate
* Should the player character die, player will control any descendants the character has, thereby continuing the life goal
* Should a character not have any children, the game will be lost
* Descendants can be adopted, or created by magical means
* Descendants will gain an amount of their parents’ items, depending on what was easily accessible at the time of the death
* The player character can ‘retire’ at any time and the descendant will continue their goal
* The player gets weaker as old age takes its toll
* The player can die of old age
* Certain things are also transferred to the children, such as titles
* (Even More Future) This may depend on the cultures of the holdings. 
* Anything that a VIP can perform, can be performed by the player

## Opinions

* Every VIP will have a set of ‘opinions’ - (example: Bravery, Love of Money…)
* These opinions will determine their personality
* People with similar opinions will get along better
* People who follow or admire a person will gradually shift their opinions to meet his
* Religious following is considered an opinion
* Opinions are greatly affected by the town the character grew up in, and their parents (characters born in a merchant town will tend to like money, characters born to a general will be braver)
* (Even More Future) Opinions can change over time depending on success and failure
* Dumb followers will have their opinions determined as a group
* It is possible to persuade or ‘persuade’ people to change their opinions

## Humans and VIPs

* VIPs are characters which are tracked by the game and can take decisions
* Other characters (‘dumb followers’) are just considered a number with any traits being a randomly determined as needed from group data
* VIPs can take decisions every ‘turn’ which effects what they’ll do and may affect the world
* The decisions made will depend heavily on their personality (any opinions will modify the weighs of certain courses of actions)
* VIPs may entrust others to do their bidding
* VIPs may have VIP followers (as well as dumb followers)
* Followers who are very loyal will take decisions based on their master’s character
* VIPs may be communicated with and information, news, quests or whatever is transferred
* VIPs may own land, towns and take decisions for the town
* The character can be considered a player-controlled VIP for all intents and purposes.
* On the local map, characters will be generated as ‘VIPs’ – with their opinions set based on a weighted average depending on the town’s character.
* Upon unloading all data related to these VIPs is lost – effects on the town are absorbed
* Upon unloading all data related to these VIPs is lost – calculations are redone to the town’s average, income and related to compensate for what happened on the local map
* (Feasibility?) When near a town, all characters will temporarily turn into VIPs and calculations will be made (and retained) up to the point where the player leaves the town
* (Feasibility?) All humans are considered VIPs and the entire economy and all town decisions are done upon individuals. It is possible to make friends with the lowliest farmer who will remember you and have stories about his life.
* Characters can become VIPs when the game has determined they are important enough to merit it.
* The player character can ‘create’ VIPs in this manner 

## The Mission

* There should be many ways to convert the masses
1. Building or Paying for the building of temples
2. Destroying other temples, or having them destroyed
3. Becoming famous, or helping other people of the faith become famous
4. Forced conversions
5. Charity
* There should be no need to do the mission directly, becoming successful should also cause followers to increase
* Player is free to ignore the mission and go off doing anything he wants
* The more followers a god has, the more the god can affect the world
* The more religious conversions which are made by a character, the more likely the god is to help him out in times of need
1. Deus ex Machinas
2. Skill increases
3. Luck increases
* The amount of followers is described at the end of a character’s life and counts as his ‘score’
* Going directly against the mission should have serious repercussions

## Settlements

* Every settlement is composed of a number of ‘districts’. Examples: Housing District, Military District, Foundry District, Market District 
* From an economy point of view, each district does something to the town’s bottom line 
* Districts may be improved , this requires resources and skilled population
* Characters may wander around the districts if they choose to do so
* Towns and districts are designed ‘randomly’
* In the game view, districts are composed of a number of maplets
* Maplets are created using an external program and represent buildings (example: House 1, House 2, Foundry, Castle)
* These maplets are dropped ‘randomly’ in a district in order to populate it
* Each maplet has a number of tags which allow the game to choose the right one to place in a location
* Towns may be captured in some manner
1. Conquest
2. Democracy
3. Divine Favour
4. Bribery
5. Purchase
* The town leader can choose which districts to build and which to improve
* The amount of districts available is determined by the size of the settlement

## The Economy

* Generally the economy will work using the following pattern:
* Fixed Resource -> Processed to Raw Material -> Processed to Intermediary Material -> Finished Good
* Resources are visible on the world map
* (Future) May need to be prospected or discovered
* Processing is done in the appropriate district
* Some Finished Goods have a market value which increases the town’s income
* Other Finished Goods are required for building, or military or the like
* Goods may be traded 
* Trading is done using caravans
* Trade Routes may be raided
* Batches of materials are tracked across the map by the game, so it is possible to raid, destroy or steal some items in transit or while stored in a warehouse
* (Future) The player character can ship batches of goods, or have them shipped.
* (Distant Future) The town does not trade, merchant VIPs do, and the town takes a cut.
* The price of a good is dependent on the supply/demand
* Some goods are worth more in other locations, and it is possible for a player to be a merchant instead.
* VIPs and towns have certain requirements, and will demand goods to satisfy that requirement
* Requirements depend on social class and available income
* (Future) VIPs can increase prestige by satisfying requirements using more expensive goods than needed – positional goods are handled this way
* The effects of positional goods is clearly visible. Rich people have houses made out of different materials et cetera.
* The income of a town and the income of its civilians is not necessarily tied. It is possible to have rich civilians but a poor town.
* (Distant Future) Economy is very realistic, it is possible for a VIP to ruin a city by performing dumping, or cause a shortage to make money later.

## Parties and Underlings

* VIPs can have followers
* Movement of people on the map can be tracked (or scouted)
* VIPs can give orders to their underlings to perform actions on their behalf
* Dumb followers can be armies or civilians or whatever
* Possible to lay siege to a town using dumb followers. Or raid trading routes. Or block off a resource.
* (Future) Tactical Map will intelligently group parties in combat, able to direct an army
* Limit to dumb followers, hierarchy of VIPs required
* VIPs may disregard orders, work behind your back et cetera
