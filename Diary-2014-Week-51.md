# Development Diary 2014 - Week 51

Milestone 12 is almost done now, so this week involved quite a bit of polish and the fixing of the small nagging bugs which I hadn't yet gotten to.

The biggest visible change is that of changing the world map graphics. They now look much less comical, and I replaced the single-colour tiles with the base tile of the wilderness (so swampy areas now look like swamp tiles).

I also added the footpath generation code to the world map - so now cities and sites of the same civilisation now have roads between them.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_51/WideMap.PNG)

I also updated the loot dropping code. Now vanquished enemies always drop loot and food, but have only a 10% chance of dropping equipment - that should help reduce the massive clutter.

I also did a bit of additional work on sites. Now sites will automatically reinforce with units every month (until they reach their limit). Moreover, it's possible to clear out a site (which marks it as abandoned). Abandoned sites are reclaimed every month by the owner of the region - so bandits will reclaim their sites unless you destroy the actual camp. Speaking of, it's possible to destroy bandit camps too.

I also put in a quick implementation for civilisations - now each civilisation has it's own flag (there are currently 4 human ones, one for orcs and another for bandits). Human civilisations also have their own randomly generated name. I'll work on expanding visibility for civilisations in the future, and also make them do...something.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_51/newSettlementDetails.png)

With Milestone 12 being so focused on the world map, the next one will focus on dungoneering and be less about world-building and more about actual gameplay. I'll also probably put up a video detailing everything done with Milestone 12.