# Development Diary 2014 - Week 50

And this week the work on Sites continues. Right now I'm thinking a bit long term, with updating the counts of characters in it (which will allow you to 'scout' the site before you consider exploring it).

Right now, if you succeed in removing all Warriors from within a site, it gets abandoned. Later on I will be making the thing more dynamic, with the prior owner reclaiming the site, and active ones reinforcing the site with new characters. And later on this will lead to some economics.

So far the regeneration thing seems to be working properly. When you regenerate a site, it considers the new owners and the actor type counts and keeps the same map structure (except for hiding/showing items depending on the current owner) and simply replaces the Actors with new ones. I may need to change this somewhat in the future (so you can retain familiar characters) - but it works well for now. Below is a hunting lodge overrun by bandits, and the same one under the ownership of a human faction.

![Bandit](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_50/Camp1.png)
![Human](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_50/Camp2.png)

I also gave some attention to the world map. Bandits can now claim sites for their own. And to make things make more sense, I've added flags. Each human civilisation has it's own flag, as do bandits and orcs. The flags are currently just static single-coloured ones for each human civilisation - I might do something proper in the future. I also (finally) cleaned up some of the graphics which had lines on the side.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_50/Flags.PNG)

The coming week I'll probably finish off sites. Change the drop rates for bandits, and I might actually change the graphics of the towns/cities on the world map (I found some nicer ones, we'll see).