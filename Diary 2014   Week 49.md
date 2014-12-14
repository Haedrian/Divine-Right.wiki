# Development Diary 2014 - Week 49

And this week I finished off the framework for the Site generation. Finally finished off the site maps. For the stables I hard-coded ( :( ) in a paddock-type thing for the horsies to stay in. I also adapted the same thing for the farms (so we have animal pens now). Looks rather good though.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_49/horsies.PNG)

Now that that's done, I set about getting them to generate on the map. Wasn't too difficult to do so - just replace the resource with the appropriate site. Fish ones generate on the closest shore instead. Right now they can be owned by Orcs (which now produce an area of control around their dungeons) or humans. I'll work on bandit-owned before too long.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_49/newInterface.PNG)

I then took a minor break to fix a number of small irritating bugs and make some proper improvements I've been wanting to make in a while.

I fixed an issue which meant Arctic regions weren't being generated properly.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine Right/Screenshots/2014_49/better.PNG)

I also took a look at the game log. Instead of having a small and expanded version, I now have a 'single line' one for the small, and removed it from being hide-able. So now the default version is a small discreet single line thing (so you don't miss anything) - which can be expanded when you click on it.

I also reworked the walking speed/hunting procedure. Random encounters were too random, so I made them pretty rare now. I also removed the top part of the interface (because they were terrible). Now if you'd like to hunt - just right click and Hunt - and depending on how skilled you are, you might succeed. Also instead of always telling you how hungry you are, it'll only show a small icon when you're hungry or starving.

So, now I guess I'll fix a few more silly bugs, and then make it possible for bandits to own sites, and to clear them out. 

