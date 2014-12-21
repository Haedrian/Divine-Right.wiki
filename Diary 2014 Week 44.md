# Development Diary 2014 - Week 44

This week wasn't very productive. Namely due to EU4:AoW coming out and me playing the dirt out of it.

## Random Encounters
Random encounters still had some bits left to be done, so I did work on that. Went somewhat overboard on the desert, with a randomly generated oasis and stuff.

![Oasis](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_44/DesertOasis.png)

So random encounters are now done. There's also a chance of bandits popping up. Right now it's all done pretty basically (an RNG) - but later on I'll put in some 'degree of control' on a bandit camp which causes them to spawn in certain areas, and allow you to thin out the camp by hunting them gradually.

Now random encounters have a pretty small probability of happening whilst travelling on the main map. But sometimes you'll really not want them to happen and other times you might (maybe you want some food or target practice or stuff). So I introduced the 'travel method' interface as shown.

![Walk Method](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_44/walkMethod.PNG)

Basically if you sneak, depending on your skill you'll get less encounters. If you hunt you'll greatly increase the chance of encounters.

## Dungeons Revisited
So that being done. I started on revisiting the Dungeon concept. Before they were just small collections of rooms with guard and treasure rooms, but now I'm going to work them into fully-fledged complexes where orcs live.

They are horrendously difficult to attack, so they're more for higher-level characters more than anything else. Even an orc 'civilian' is a match for a starting character.

So now that orcs actually live there, I'm adding a mix of different cave rooms for them to you know, smith, sleep, eat or whatever. This also introduces an extension of the maplet system to allow herds of animals to be generated.

![Farm Room](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2014_44/farmRoom.PNG)

So that's it for this week. Once the dungeons are regenerated, I'll probably work on food, expand trading a little bit and then either work on haunted ruins or something else (like clearing persistence) - I'll have to see.

[On an unrelated note. I found the word "preclude" hidden in one of my comments. Had to look it up again because I had forgotten what it means. Lovely word by the way]