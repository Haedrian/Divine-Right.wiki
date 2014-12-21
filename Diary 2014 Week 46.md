# Development Diary 2014 - Week 46

This week was back to working on the site generation, but it also necessitated large backend improvements to the way Actors are generated.

Originally the Actors were generated in a manner similar to how map objects are placed, using a system of tags. To get this to work properly, I ended up with a lot of hard-coded stuff and specific code to create levels of warriors for instance. 

I took some time and rewrote it, so now we have a simple Database which has everything, and a very simple function for generating actors. You basically give it a total amount, a Profession (Warrior, Worker, Priest, etc...) and an Owner (Orc, Bandit, etc...)and it'll generate all it can and automatically balance out warriors too.

So far only sites are using this new code, but I'll rewrite the others in the near future. The beauty of this is that now I can simply change the site owner and all actors generate correctly.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_46/BanditCamp.PNG)![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_46/orcCamp.PNG)

The above shows a bandit takeover of a mining camp (they have no workers) and an orc takeover of a mining camp (who does).

Incidentally, I co-opted the Wilderness generation code so that changing the background terrain of a map is just as simple.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_46/HumanCamp.PNG)

And that's quite a bit of work done, but wait, there's more.

My next and current task is allowing the maplet themselves to more easily define congregation areas and patrols. It is now allowed to define (at maplet level) whether we want actors (of a particular profession and owner) to wander around that area, or we can put it in as part of a more complicated patrol route.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_46/maplet.PNG)

I've highlighted how it works for better visibility. You can also give patrol points their own name so you can have separate routes. Patrol point code isn't completely done yet, but won't take too long.

For now Actors will stick to a single mission (unless they need to attack the player or something), but in future it'll be pretty easy to have a character patrol a little, wander around the main map doing nothing, walk towards a congregation point and stay there a bit, then back to patrols.

Next week I'll probably finish off converting the rest of the Actor generations to use the new code, as well as actually completing the sites.

