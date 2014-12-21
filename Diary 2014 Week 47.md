# Development Diary 2014 - Week 47

And this week we're back to site generation. The lovely thing about site generation is that a bunch of limitations or "this'd be nicer if" moments come up which causes quite an interesting amount of additional development to happen.

So, I finished off maplet-defineable patrol routes... and had some teething problems.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_47/trafficJam.jpg)

Namely because of the patrol routes happening in narrow corridors and spanning multiple directions, you'd often get a gridlock like that. Necessity being the mother of invention, it is now possible for NPCs to push past friendly NPCs. They temporarily share the same space and this fixes it all. The player can also do this, which also fixes some issues.

And moving back to the Site Generation, I finished the code for farms. The one in this screenshot is left fallow after being taken over by orcs.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_47/orcfarm.PNG)

And then I worked on the code for fishing villages. This brought another 'nice-to-have' to light, namely having paths between the buildings. Using some clever hacks with the pathfinding code, it is now possible to define at maplet level a footpath node. You can also mark some as primary. The footpath generation code now goes through each node and connects each node with every other primary node (giving you a star topology of sorts). I tried a ring topology as well but it didn't look as good.

And so I present the fishing village with footpaths.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_47/FishingVillage.png)

The next site to create according to the list is apparently the stable. Since I'm going to want a paddock, and the 'walls' are going to look ugly (probably), I may need to revisit how walls and doors are handled. Going to be a long week....