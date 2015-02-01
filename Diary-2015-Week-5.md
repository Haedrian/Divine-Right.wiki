# Development Diary 2015 - Week 5

So, firstly I apologise for the lack of Developer Diary for Week 4, but I was at the Global Game Jam and really had no time to do it. So this week's diary will speak upon developments done for both weeks.

So, the dungeon system is now completely done. They're placed around the main map randomly and you can go in and have a quick exploration and visit as many levels as you can before you lose your nerve or get slaughtered.

[Here's a video on dungeon traversal](https://www.youtube.com/watch?v=Y5LUkMOgkpo)

And next are the changes to the combat system to try to make it more fun and interesting.

This started with some minor usability fixes (now it's possible to walk into an enemy to attack them). I've also added some additional 'armour' to the player character depending on the level of the shield. This regenerates in a matter of minutes and is there to make the player character harder to kill. When I get to creating proper VIPS, they'll be endowed with the same power.

To make it more obvious that an attack was taking place (as well as to show the outcome without needing to read through the logs) - there are now flashing icons on the defender in any attack showing the outcome.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2015_5/attack.PNG)

There are icons for hit, miss and "failed to penetrate armour" and icons for hand to hand as well as ranged attacks.

Ranged attacks are also implemented now (at least for the player character). You require a bow to perform them (which has it's own slot, so no need to stay swapping items when the enemy closes in), and although they're more inaccurate than a hand to hand attack, they're pretty powerful.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2015_5/bows.PNG)

Ranged attacks currently don't require ammunition and I'm considering leaving it that way.

And to finish off, I've introduced the concept of enemy 'classes'. You may notice icons on the right side of the enemies - those represent their class (currently "Warrior", "Brute","Defender","Ranged"). The classes are assigned randomly and mean a change in attribute distribution, as well as the price of the weapons and armour.

Brutes are less armoured but have nicer weapons. Defenders are more armoured but have weaker weapons. Warriors are balanced, whilst ranged also have a ranged attack.

I still haven't implemented ranged attacks for enemies, but that won't take too long.

This week I'll probably finish ranged attacks, and then move towards the ability to throw potions. After that, I'm not so sure. I'm considering adding 'special attacks' to break the monotony of combat, but still not entirely sure.