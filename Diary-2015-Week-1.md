# Development Diary 2015 - Week 1

Welcome to the first Diary for 2015. This week saw the continuation of work on the Dungeon generation system, not to mention some technical fixes which I've been wanting to do for quite some time.

So, I changed the way unseen items are displayed. Originally they were 'darkened out', but this had the issue of making complicated shapes (such as the stairs down) look unrecognisable, as well as making the walls disappear (which was a bit of a problem if you needed to know where you had explored already).

So now instead they're semi-transparent.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2015_1/DungeonSummoning.PNG)

So, now a thing about Dungeon Monsters. Dungeons will be populated by undead (of which I have a number of difficulty levels already). Dungeon Monsters will be summoned by a collection of special "summoning circles" which are strewn around the dungeon depending on the difficulty. Each monster spawned in this manner will randomly pick a room to patrol around. Summoning Circles may be disabled by the player which stops them spawning. This way the dungeon remains pretty dynamic and there is an impetus to disable the circles so you can explore in peace. Or not, if you need the practice.

This also meant the creation of the "Undead" anatomy, which currently is differentiated from the "Humanoid" one by the inability to bleed out.

And then came a bunch of days for doing technical changes. Now the game time uses a proper Event system (instead of the hacked mess I had earlier). I also (finally!) normalised each Location so the code for loading/unloading is much cleaner instead of copy-pasted and modified 4 different times.

And now this week I'm working on treasure chests. These will be strewn around in certain rooms and will work as expected. Then it's onwards to continuing the rest of the rooms.