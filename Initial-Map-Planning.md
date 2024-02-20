When initially experimenting with creating a map, the two main concepts I wanted to implement were 1) having a good sense of verticality without compromising sightlines or giving the higher ground an automatic advantage. 2) I wanted to incorporate some sort of water feature, as I was inspired by replaying the first few levels of quake and seeing the use of water features being used as dividing lines between areas. 

![IMG_1101](https://github.com/sonkiboy/HKQuakeMap/assets/116220024/d4eed297-fce3-458c-9ae0-f88f813ef145)

In this first sketch, I first planned out how symmetry was to come into play. I like to define the center point of my level, then draw out the X and Y axis of symmetry for reference. Initially I thought of doing it mirrored over the X (blue line), but instead decided to mirror it over both, creating a diagonal axis of symmetry. Once that was defined I worked on how I wanted to implement the the goals of verticality and implementing the water feature. From this I developed the idea of having two upper paths on each side of the central battle arena, and have two waterfalls flowing down from them. This leads into a river that divides the map along the central X axis with a bridge crossing over, referencing a feature in Quakes first level. 

![QuakeRiver](https://github.com/sonkiboy/HKQuakeMap/assets/116220024/4fb6b4d6-ae0a-40fb-82f6-aaaa4acc4701)

While I liked the idea of having the two upper halls that look down onto the main battle field, and how the two opposing sides could fight each other at a distance, and those in the bottom could be fighting either along side, or having their own battles, centralizing the action. However, I worried that these platforms would have an inherent advantage. To try and combat this idea I experimented with the idea of cover and how the upper areas have little to no cover, and the lower arena has multiple options for cover and escaping combat if needed. While in theory this might be a solution, I intend on having this element being a big focus when it comes to playtesting.

After I got the initial shape of the arena, I moved on to thinking about routes from the two team spawns. The easiest one was creating the path of least resistance to the battle arena. Ultimately this just took the form of a straight hallway from the spawn to the arena, it's the quickest way to get there, but you are directly in the line of sight of anyone who might be waiting in the arena. To make sure this didn't turn into spawn camping, there is a staircase that descends to the spawn area. 

Next were the two upper paths, and this is where some of the more asymmetrical elements of this level come into play. Each spawn has an exit forward to the main path, but there is also an exit on the spawns right that leads up to the upper path right of the spawn. However, while this is a quick way to get to the upper platforms, there is a disadvantage to this.

![image](https://github.com/sonkiboy/HKQuakeMap/assets/116220024/60af5645-6790-4d4f-b7b4-9fe78f639218)

There is a box at the end of the hall where the enemy team can come up, which is the more offensive side for each team. This path is always the left upper path of the spawn, which can be accessed by going down the main path and branching off before entering the arena. The addition of the box gives the enemy team an advantage as they have a place to cover and peek from to hit oncoming players. 

![image](https://github.com/sonkiboy/HKQuakeMap/assets/116220024/2db668aa-6263-42fc-9037-8ad8e71d37de)

The attacking player is then put at a disadvantage as they won't be able to attack the enemy while they're in cover, unless the attacker has a grenade launcher. Attackers also have to emerge from a staircase right into the enemy's line of fire, as opposed to a corner that gives them an area to cover and peek. This creates two alternative routes for each team, one that is more offensive but risky, and one that is defensive and safer. 

However, even with these three different paths, gameplay felt pretty predictable. Once you get into the arena, you either run in fight and die, or you fight and retreat back the way you came, just to go back out and do it again. This is where I added the under paths. These are paths that are underneath the upper paths on either side of the arena. Behind the falling waterfalls are open doorways that lead from the arena to the under paths, however you do need to make a jump to get within or you fall into the river. Less of a risk and more of a small obstacle, as you can still jump out of the river. 

There are also entrances on each spawn side that branch out from the main path. To entice players to come in here rather than get some cover, there are health pickups that spawn in the center of the paths. I also added some boxes for cover on both sides, to create smaller, more duel centered battle areas where two players can fight for the health pickups. 

With all of this in mind, I made a much more clean and refined version of the map.

![QuakeMultiplayerMap](https://github.com/sonkiboy/HKQuakeMap/assets/116220024/f78856c8-d214-48ba-99d6-21630c5eeb98)
_- Upper Left Note: Above path and under path are on both sides._

This is a cohesive map of what the map looks like. It's split into two, divided by the red line in the photo to show both the above path, and the under path in one map. Both sides are completely identical, so while it feels asymmetrical, it's just mirrored over both axis. 

Testing will be needed to evaluate whether or not the upper and lower concept will work and if there is one strategy that trumps them all. 