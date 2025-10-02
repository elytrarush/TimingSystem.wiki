## Creating the track

To create a track, you start by doing the track create command.

`/track create BOAT <insert track name>`

While executing this command, 2 hidden things will happen. First of all it will take the item you are currently holding and save as GUI item for the /tt menu. Second of all it will save your exact location and rotation as the spawn of the track. If you messed them up, don't worry as it will be explained how to fix them both later in this guide.

> If you get an error, it is most likely because you are not holding an item, or that you didn't put in the type of track with all CAPS as the tab completes suggest.

## Setting up a region.

So when the track is created, the next step is to configure it. A track in TimingSystem is mainly built up by different type of regions. When setting up these regions it is important to pay attention to detail, as any mistakes might end up creating a faulty track resulting in a bad driving experience.

So let's start by setting up a start region.

### Selection

Regions should have an appropriate size, which is mainly made up by 2 factors.

1. Track boundaries. It is expected that regions are covering the full width of the track, and sometimes having a bit more margin to the sides could be good to play it safe.
1. How fast the drivers are going through the region. if you have very high speed, then the region should be long(at least 20 blocks) to make sure drivers are recorded passing through the region. If you have very low speed, a region normally can be short(3-6 blocks). Failure to have large enough regions can be problematic during races, as missing a checkpoint or startregion could have catastrophic impact on someone's race. It is normally better to have slightly larger regions, because it greatly reduces the chances of people missing regions due to small lags, which is quite common.

To create the region, first step is to make a world edit selection. Easiest way is to do //wand, and left click the first corner, and then right click the second corner.

:warning: **VERY IMPORTANT! :warning: Make sure your selection is ALWAYS one block deep into ground, and one block up above ground when dealing with boat tracks. If you only make the region above ground, you risk having players frequently miss the region.**

Here is a picture of a selection I've just made for a start region. It is quite large as the speed here is very high. (The particles for my selection is vizualised with WorldEditSelectionVisualizer, which is a server side plugin.)

![Selection](https://i.imgur.com/H3CTkmW.png)

Once you have a good selection made, the next step is to place yourself in a good position. Even if it is not explicitly said, when creating a region it always stores your position. This act as a spawn location of the region. For start regions and checkpoints it is very important that these are choosen carefully. In some scenarios players might be teleported to these locations and have a boat spawned for them. You could imagine it is not very good if this position would be up in the air somewhere, or if it is in the middle of the racing line. If you forgot to place yourself correctly, it is possible to later change this position without having to redo the region.

I normally place myself of the racing line, shortly after the selection of the region, looking in the direction you are supposed to go.

![Player placement](https://i.imgur.com/fQUrN2U.png)

### Saving the region

With a selection and proper position of your player, we are now ready to create the region.

`/track set startregion <trackname>`

If you ever want to visualize your regions, you can use the command `/track edit <trackname>`. Simply walking into a region will now tell you its name above your hotbar. To remove the visuals, just do `/track edit` to clear.

## Setting up your track regions.

Now when you know how to create a region, we can go over what regions you need for your track to work.

1. START/END. First of all you need a startregion. This is the region that will start, save and restart your time when passing it. If your track is supposed to have two different start and end locations you will have to create an endregion where you want the timer to stop. `/track set startregion <trackname>` `/track set endregion <trackname>`

2. CHECKPOINT. For the track to work, you also need at minimum one checkpoint. A checkpoint is a region the driver has to pass before the lap is complete. It has 2 main purposes. The first is to make sure the driver is not allowed to skip parts of the track. With checkpoints we can force the driver to stick to the planned route of the track. The other purpose is that checkpoints are used to determine the distance between drivers during races. If you have very few checkpoints, these time gaps will not be updated too often. A good reference would be to have a checkpoint every 5-10 seconds or so of track length, which normally equals to between 2-10 checkpoints per track. `/track set checkpoint <trackname>`

⚠️IMPORTANT!⚠️ Every region has an index. This number is used to keep track of multiple regions of the same type. When creating the first checkpoint it will create a region with index 1. If you run the same command again it will create a new checkpoint with index 2. If you want to edit previously created checkpoints, you need to specify which index you want to update. To replace the checkpoint with index 2. You do `/t set checkpoint <trackname> +2`. If you want to remove a checkpoint with index 2 you can also do /t set checkpoint <trackname> -2. You can also remove all checkpoints at once by doing `/t set checkpoint <trackname> -all`. Selecting with `+/-<index>` works similar with many types of checkpoints and also track locations which we will cover next.

These are all regions necessary for the track to work. However, it will still not start a timer if you try to go over the start. This is because the track is closed by default. However if you wanna test to see if it works, you can do `/s override` to allow you to test tracks that are closed.

But there is also multiple other regions which I will continue to explain below.

3. RESET. The reset region is a forbidden region where the players will be instantly be reset. If you have a track where you can easily fly off, and not get back up on the track. It is a great idea to put a reset region so the players falls down into it when they go off. Default in time trial, drivers entering a reset region will be reset completely and have to start the track from the beginning. During a race, a driver that hits a reset region will be teleported back to their last passed checkpoint. `/track set resetregion <trackname>`

4. PIT. So to mimic real life racing, we give the option to require a driver to perform a number of pitstops during racing. The pitregion just gives the driver a completed pitstop when it is entered. The only limitation is that you can only get 1 pitstop per lap. Good to know is that there are also a third party plugin called Pigstops, that is an alternative system on how to complete pitstops. If pigstops are used, there is not supposed to be a pit region. `/t set pitregion <trackname>`

5. INPIT. This is a very optional region. It is only used to display that a driver is IN PIT on the scoreboard during races. It is a good way for drivers and spectators to see when a driver is in the pitlane. A bonus effect is that it also covers the time gap while it is very inaccurate during pitstops. `/t set inpit <trackname>`

6. LAGSTART and LAGEND. These are regions used to prevent people from getting lagged times during timetrials. Explination on how to set them up is not available yet.\*

> Bonus! To keep track of all regions your track has defined, `/t regions <trackname>` will list them all. By clicking the region you will also be teleported to its location.

## Setting up your track locations.

Each track currently has 4 different type of locations available to use.

1. Track spawn. This is the location you teleport to when you do `/tt <trackname>`. This should be located on the ice, but as far back from the start/finish that is possible to let people reach speed before passing the start line. To set the location you place yourself where you want it to be, and look at direction you want people to spawn in. Then you execute `/t set spawn <track>` to save the spawn location.

2. Leaderboard. If you have holographic displays set up you can specify where to put a leaderboard with `/t set leaderboard <track>`. You can add multiple leaderboards for each track.

3. Grid. When hosting a race, people start from grid positions. They are manually placed with `/t set grid <track>`. When having `/t edit` activated, you can see grids marked with a white little dot.

4. Qualification Grid. These are optional, but if you have defined qualification grids, it will use these instead of the normal grid when starting qualification heats. `/t set qualygrid <track>`

## Opening your track.

Now hopefully your track is setup and ready to go. As default, every track is closed and no time trial will be started. If you want to test your track before opening it up to the public, you can activate `/s override`. This lets to try out tracks that are closed from public access.

Once you are happy with your track, you open it to the public with `/t set open true <track>`.

## Extras

### Setting up track options.

In TimingSystem there are track options. Each option is represented with a char. Default for boat tracks is the have the flag 'b' active. This flag makes sure that your time trial timer stops when leaving a boat. This is to prevent cheating by leaving the boat. If you are just starting out, there is no need to change the track options. However if you want to learn about different possible features, they are explained more on this page [Track Options](https://github.com/elytrarush/TimingSystem/wiki/Track-Options).

> Here is also an [slightly outdated video](https://youtu.be/FAjePtiJvEM). ⚠️YOU SHOULD NOT SET AN ENDREGION IF YOUR TRACK IS A CIRCUIT.
