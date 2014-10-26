# Development Diary 2014 - Week 43

This week I'm working on Random Encounters. This lead to a number of requirements, namely:

* The ability to stack items (nobody wants to kill an elephant and end up with an inventory full of single meat
* Animals
* Wilderness Generation

Item stacking is done, now you get a number telling you how much item you have, and the value increases as expected. You can also eat meat to watch the number go down. When I get to food/water I'll just automatically take it from his inventory to make it nicer for the user.

![Yes I just murdered a sheep in the middle of the town](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_43/M11Meat.png)

Animals are pretty much done. They live in Biomes, are aggressive, not aggressive, domesticated and live in herds. I'll be using them mostly for random encounters, although the domesticated ones will turn up in towns and later when I rewrite the dungeons they'll be there as livestock too. Herds will spawn next to each other, and I'll probably set some aggressiveness sharing so that the moment you attack one, they'll all jump on you. I'll see.

And right now I'm around half way done with the Wilderness Generation. Jungles, Forests and Grasslands are done. Deserts are going to (possibly) have an Oasis so that's not entirely done. Generally you'd only enter the Wilderness in case of a random encounter or when you decide to hunt, so they're not as polished as they could be.

![Camels !](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_43/M11Camels.PNG)

And that's about it for this week.