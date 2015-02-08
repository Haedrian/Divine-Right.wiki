# Diary 2015 Week 6

This week I finished off ranged attacks (though no thrown potions yet). Now enemies can attack using ranged attacks. This is limited to those having the 'ranged' class, and they work in pretty much the exact same manner.

I will later on have to go through the previously created enemy generation code so bandits for instance will turn up more ranged than usual.

So then I kinda forgot about the thrown potions thing I wanted to implement and dove right into the special attacks.

I was initially going to do the usual special attack trope thing where you have some 'fixed' special attacks which do something specific (increased damage or accuracy or whatnot) and which you unlock as your skill increases, but then instead I went for a more unique thing.

Basically each special attack is composed of a number of different 'effects' (damage, amount of targets hit, amount of attacks and so on), and these are determined randomly (according to a number of rules). How many 'points' (and therefore how powerful they are) is determined on generation and also determines the level requirement of understanding that special attack. Special attacks are then learnt by reading particular books which may be found around dungeons (and perhaps later on, sold by vendors).

Phew, time for a screenshot I think.

![](https://raw.githubusercontent.com/Haedrian/Divine-Right/master/Divine%20Right/Screenshots/2015_6/consistancy.PNG)

So, there's the 'new' attack interface with the slots for special attacks underneath. Mousing over gives you the details for that particular attack - which are those effects I talked about earlier. The names are randomly generated. This particular one Sunders 3 damage (reduces how powerful enemy armour is), pushes the target back 1 square, and attacks 2 targets at the same time.

So for the rest of the week I still need to get the attacks to actually, work, and need to see how the learning books are going to work. Then it's back to throwing potions.