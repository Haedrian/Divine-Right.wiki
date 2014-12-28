# Development Diary 2014 - Week 52

Was quite an interesting week this one. [Milestone 12 is now released](https://github.com/Haedrian/Divine-Right/releases/tag/v0.12). I also went through the trouble of recording a video detailing the Milestone 12 changes.

[Video can be found here](https://www.youtube.com/watch?v=pDd7rfKfTR0)

And Milestone 13 was started. This Milestone will be about making the game more 'gamey', with some changes to the combat system and some proper dungeoneering.

For now I've started work on the dungeons.

Dungeons will work as follows. There will be a number of rooms thrown about, connected by pathways (they won't follow a rigid structure like the Orc Citadels though). There will be a pair of entry/exit rooms (for leaving or going in deeper). They will also spawn copious amounts of undead and have other special types of rooms.

I'll go into more detail as I actually finish each thing.

The room generation is already done, I have a lot of control on the size of the rooms and can drop maplets into rooms, so the next step will be to put in proper maplets.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_52/dungeon.PNG)

Under the suggestions of M and V, I implemented 'exploration code' with ray tracing and a limited line of sight.

The player can only see a particular radius of unobstructed tiles. Unexplored tiles show up as black, and explored and unobserved tiles have a 'fog of war' feel to them - items are darkened out and actors won't be displayed.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_52/Explore.gif)

Well that's all for this week. Next week I'll continue to work on the separate maplets to make the dungeon pretty interesting. As I go along I'll implement other features as needed.