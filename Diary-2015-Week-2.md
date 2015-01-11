# Development Diary 2015 - Week 2
This week was a mix of different things, all based on the dungeon system.

So, there was the usual addition of 'decorative' rooms which work pretty much as expected. However I also added a number of special rooms, each bringing with them a particular subsystem.

So, the Treasure Room, is a room with stuff in it to loot. Unless the orc citadels, where all the looty items are just running around (and terribly hard coded), these are in nice neat treasure chests. Each treasure chest generates an number of items within it (the deeper the level the nicer the items are) - and treasure chests can be looted using a simple interface. Basically you click on the items you want and you just take them. You can't put any stuff into the chest yet - that might happen later - much later.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2015_2/treasure.PNG)

That being done, there's also a new subsystem on blessings from your Deity. You can find altars strewn around the dungeons, and it is possible to uncurse them and then pray at them. Depending on your Ritualist skill you can be given any of a number of blessings - from simple ones like a temporary increase in attributes - to awesome ones like the magical execution of a number of enemies.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2015_2/temple.PNG)

The above subsystem lead to an additional system of "Effects" - basically allowing a temporary effect of some sort (currently in use for attributes) to be used upon a character for a period of time.

But that's not all. There was also the addition of a new item called a "Wishing Well". You throw in a number of coins (10, 50 or 100) and you may or may not receive a piece of armour or weaponry worth 10 times as much.

So, this week was pretty eventful. Next week should be just as interesting. The upcoming plan is an implementation of a potions/poisons system. It'll be something inspired by how it works in Nethack - so you won't know what a particular potion is until you actually drink it (or use it somehow). For now the plan is to just make them drinkable, so I'll need to revist them a bit when I implement throwing items as weapons. 