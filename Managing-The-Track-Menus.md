# Track Menus

### The TT Menu

The TimeTrail menu (`/tt`) only displays open tracks.

### The T Menu

The Track menu (`/t`) is an admin-only command which displays all tracks, regardless of their open state.

# Managing the Track Menu

## Track Weights

Each track in the Track Menu has a [weight](https://github.com/elytrarush/TimingSystem/wiki/Creating-a-Boat-Racing-Track#track-weight). Tracks with higher weights are displayed first in the Track Menu, whereas lower weights are displayed last.

## Track Tags

Tags are used by the Tracks Menu to filter out tracks. For example, you could have a seperate tag for easy, medium and hard tracks.

Tags can be created by running the command `/timingsystem tag create [TAGNAME]`.

You can set an item to represent the tag with `/timingsystem tag item [TAG]`. This takes the item in your hand as the new item.

Set a colour for the tag name with `/timingsystem tag color [TAG] [HEXCOLOR]`.

Set a weight for the tag with `/timingsystem tag weight [TAG] [WEIGHT]`. The default weight is 100 and tags with higher weight values are displayed first.

Delete a tag with `/timingsystem tag delete [TAG]`.

Learn how to give a track some fancy tags [here](https://github.com/elytrarush/TimingSystem/wiki/Creating-a-Boat-Racing-Track#track-tags)
