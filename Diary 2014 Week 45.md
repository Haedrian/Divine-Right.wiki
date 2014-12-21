# Development Diary 2014 - Week 45

So, this week I concluded the upgrade of Dungeons to actual living areas. I also toned down some of the hole-iness of paths so it'll be less likely to end up being blocked. Pictured below is a drinking room for orcs after a hard day's work of something or other.

![Drinking Room](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_45/DrinkingRoom.PNG)

The code for hunger is now working correctly. You only get hungry whilst travelling on the main map (you need it once per day), and you'll automatically eat when you're hungry - provided you've got some food in your inventory. You can get food either by hunting or by buying it from vendors. Tavern vendors for instance.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_45/BuyingFood.PNG)

Because now food has turned into a portable item, it won't appear as decoration anymore.

And that's Milestone 11 done. Yaay and all that.

So, the next big thing are sites on the world map. Generally speaking they'll replace resources (so they'll harvest resources as it were) and later give some economic bonuses. But the nice thing about them is that they can be 'owned' and taken over by various groups (orcs, humans, bandits etc). I've already put code which allows a site to be 'recreated' when it changes hands - but there's still a lot of work to do - including regenerating actors and some other complicated things.

So for now, here's a sneak preview of a mining camp.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_45/MiningCamp.PNG)