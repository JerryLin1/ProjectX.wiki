## 2020


### June 28


Messing with particles


[![Image from Gyazo](https://i.gyazo.com/4a9de9c2ab0f5754b6a372d37e1875df.gif)](https://gyazo.com/4a9de9c2ab0f5754b6a372d37e1875df)


Dash ability with ghost after image.


[![Image from Gyazo](https://i.gyazo.com/701effefcd7716afa602d2c6db9bc6c2.gif)](https://gyazo.com/701effefcd7716afa602d2c6db9bc6c2)


Replacing ghost trail with player prefab :0


[![Image from Gyazo](https://i.gyazo.com/84a643aa2e1dcd60d6b807b4c9d80255.gif)](https://gyazo.com/84a643aa2e1dcd60d6b807b4c9d80255)'


Items have been added. Feather increases movement speed by a small amount, and the Watch allows you to use abilities slightly faster.


[![Image from Gyazo](https://i.gyazo.com/f2f10ff73d35e0245217ee39ff44588c.gif)](https://gyazo.com/f2f10ff73d35e0245217ee39ff44588c)


### June 27


More exploration:


[![Image from Gyazo](https://i.gyazo.com/f4c9a0f1337370d9a82e9bdc8588e9b6.gif)](https://gyazo.com/f4c9a0f1337370d9a82e9bdc8588e9b6)


Not too much work can be shown off here, but a lot of infrastructure code has been finished in preparation for adding in enemies and other NPCs.


### June 26
**NEW PLAN** We have decided that we wanted to make a "real", commercial game. We concluded that any multiplayer game would need a lot of concurrent players, content, and replayability to be playable. This would only be possible with good game design (This is our first game), time, and money for servers that we were not willing to spend. Because of this, we decided to use the progress we've made so far and steer course to make a singleplayer, top down roguelite. We discussed the potential inclusion of a P2P cooperative multiplayer mode as well using Mirror. Since we wanted to make this a real game, we could use Steam's own API to bypass the port forwarding that was previously required (If we can't do this, it wouldn't be too much of a loss as our game would be designed for singleplayer anyways. Some games like Risk of Rain were commercial successes even with the port forwarding requirement).


We also decided to shift the sprite sizes back to a more manageable 16x16 as the one purple hero sprite took much too long to create!


Early exploration for art style and sprites:


[![Image from Gyazo](https://i.gyazo.com/0206a31ee3507ad9706bc8a1b040a2ec.gif)](https://gyazo.com/0206a31ee3507ad9706bc8a1b040a2ec)


[![Image from Gyazo](https://i.gyazo.com/86c231661b1111286d782943ac9c5d9c.gif)](https://gyazo.com/86c231661b1111286d782943ac9c5d9c)


[![Image from Gyazo](https://i.gyazo.com/8a9b41a3c589644eb185c8dd46cc54ee.gif)](https://gyazo.com/8a9b41a3c589644eb185c8dd46cc54ee)



### June 25
Our original knight has now been completely replaced. The shooting mechanic is back once again in the form of a magic attack.


[![Image from Gyazo](https://i.gyazo.com/0037730fe0d89665df3a8d0b37e1bbd0.gif)](https://gyazo.com/0037730fe0d89665df3a8d0b37e1bbd0)


As for the multiplayer aspect of things, a problem was realized. Mirror supports P2P multiplayer, meaning that two users can connect to each others network in order to play together, as opposed to using dedicated servers that both users would connect to. With Mirror, one player would be required to forward their port which to most people, is a complicated task and definitely not something you would want from a mainly multiplayer game (There are other methods but they require an understanding of networking that we do not have). Dedicated servers on the other hand, would cost money to upkeep and could be slower that P2P connection. Since our game's main mode was going to be multiplayer, we made the soft decision to use dedicated servers with Photon Unity Networking 2's free 20 concurrent player server. They would be limited, but would provide players with an easy way to connect to games. I was personally OK with this heavy restriction, as to me (Jerry), this project was going to be more of a learning experience than an attempt at success.


[![Image from Gyazo](https://i.gyazo.com/e0b9d51e03e8ec8ea6ab7b50ef02e5a8.gif)](https://gyazo.com/e0b9d51e03e8ec8ea6ab7b50ef02e5a8)


[![Image from Gyazo](https://i.gyazo.com/be842234bb2e7c55437f325edf221286.gif)](https://gyazo.com/be842234bb2e7c55437f325edf221286)

### June 24
Work began for a sprite for a hero, who would fire magic projectiles. We also decided that our game would use a 32x32 sprite size for most things (Which is why the sword was scrapped).


[![Image from Gyazo](https://i.gyazo.com/2b4eec9cbd44d069aaa3217a7d86d7a8.gif)](https://gyazo.com/2b4eec9cbd44d069aaa3217a7d86d7a8)


### June 23
Using premade assets, it was surprisingly easy to transition to this "true top-down" to more of a 3/4 view top down. Note the animated player character, the collision with tiles, and the player moving behind and in front of objects.


[![Image from Gyazo](https://i.gyazo.com/ca02ad0c22f672a9adc9ba3a72648af2.gif)](https://gyazo.com/ca02ad0c22f672a9adc9ba3a72648af2)


A very basic menu was created that sent the user to the level when they clicked Play Game.


[![Image from Gyazo](https://i.gyazo.com/e90ddc6287d42ecf972eff1337640419.gif)](https://gyazo.com/e90ddc6287d42ecf972eff1337640419)


A dummy goblin was created, but did not have proper physics settings, leading to this funny bug.


[![Image from Gyazo](https://i.gyazo.com/1f58b23713e7086b047aab70fe106712.gif)](https://gyazo.com/1f58b23713e7086b047aab70fe106712)


We had decided that we wanted our game to have some form of multiplayer. At this stage, ProjectX was going to be a fast-paced hero-based 1v1 PvP game (Similar to Battlerite). This basic multiplayer prototype was achieved using Mirror. 


[![Image from Gyazo](https://i.gyazo.com/0630864784ae0d07fcba672b998ac866.gif)](https://gyazo.com/0630864784ae0d07fcba672b998ac866)


### June 21
In the very early exploration of Unity, a very basic prototype was created of a top-down shooter. There were walls, a movable player, and a working gun (but nothing to shoot).


[![Image from Gyazo](https://i.gyazo.com/32691cfeb4e93794ab2f15a3d05105c6.gif)](https://gyazo.com/32691cfeb4e93794ab2f15a3d05105c6)