# TimingSystem Permissions
In TimingSystem, each command comes with its own permission node, all of which begin with the base node `timingsystem.`

## Permission Packs
Permission packs are a pre-made list of permissions that can be given to a player. The packs are as follows:

### Default
This permission pack is given to all players by default.

Permission node: `timingsystem.packs.default`.
```
timingsystem.track.view.mytimes
timingsystem.track.session.timetrial
timingsystem.track.view.times
timingsystem.track.info
timingsystem.settings
timingsystem.boat
timingsystem.reset
timingsystem.timetrial.menu
timingsystem.timetrial.cancel
timingsystem.timetrial.random
timingsystem.race.join
timingsystem.race.leave
timingsystem.event.select
timingsystem.event.spectate
timingsystem.event.info
timingsystem.event.sign
timingsystem.event.reserve
timingsystem.event.listsigns
timingsystem.event.list
timingsystem.round.info
timingsystem.round.list
timingsystem.round.results
timingsystem.heat.info
timingsystem.heat.list
timingsystem.heat.results
timingsystem.heat.quit
```

### Track Builder
Extends `Default`.

Permission node: `timingsystem.packs.trackbuilder`.
```
timingsystem.packs.default
timingsystem.track.view.regions
timingsystem.track.view.locations
timingsystem.trackedit.info
timingsystem.trackedit.create
timingsystem.trackedit.view
timingsystem.trackedit.select
timingsystem.trackedit.options
timingsystem.trackedit.boatutilsmode
timingsystem.trackedit.name
timingsystem.trackedit.item
timingsystem.trackedit.region
timingsystem.trackedit.location
```

### Track Admin
This permission pack is given to OPed players by default. Extends `Track Builder`.

Permission node: `timingsystem.packs.trackadmin`.
```
timingsystem.packs.trackbuilder
timingsystem.track.here
timingsystem.track.menu
timingsystem.track.tp
timingsystem.track.view.here
timingsystem.track.view.alltimes
timingsystem.track.reload
timingsystem.track.delete.besttime
timingsystem.track.delete.alltimes
timingsystem.track.updateleaderboards
timingsystem.trackedit.delete.track
timingsystem.trackedit.move
timingsystem.trackedit.open
timingsystem.trackedit.close
timingsystem.trackedit.timetrial
timingsystem.trackedit.weight
timingsystem.trackedit.tag
timingsystem.trackedit.type
timingsystem.trackedit.owner
timingsystem.trackedit.contributors
```

### Race Hoster
Extends `Default`.

Permission node: `timingsystem.packs.racehoster`.
```
timingsystem.race.create
timingsystem.race.start
timingsystem.race.end
```

### Event Hoster
Extends `Default`.

Permission node: `timingsystem.packs.eventhoster`.
```
timingsystem.packs.default
timingsystem.event.create
timingsystem.event.start
timingsystem.event.finish
timingsystem.event.set.track
timingsystem.event.set.signs
timingsystem.event.signothers
timingsystem.event.broadcast.clicktosign
timingsystem.event.broadcast.clicktoreserve
timingsystem.round.create
timingsystem.round.delete
timingsystem.round.finish
timingsystem.round.fillheats
timingsystem.round.removedrivers
timingsystem.heat.start
timingsystem.heat.finish
timingsystem.heat.load
timingsystem.heat.reset
timingsystem.heat.remove
timingsystem.heat.create
timingsystem.heat.set.laps
timingsystem.heat.set.pits
timingsystem.heat.set.startdelay
timingsystem.heat.set.timelimit
timingsystem.heat.set.maxdrivers
timingsystem.heat.set.driverposition
timingsystem.heat.set.reversegrid
timingsystem.heat.sort.tt
timingsystem.heat.sort.random
timingsystem.shortname.others
```

### Event Admin
This permission pack is given to all OPed players by default. Extends `Event Hoster` and `Race Hoster`.

Permission node: `timingsystem.packs.eventadmin`.
```
timingsystem.packs.eventhoster
timingsystem.packs.racehoster
timingsystem.event.delete
```

### Admin
This permission pack is given to all OPed players by default. Extends `Event Admin` and `Track Admin`.

Permission node: `timingsystem.packs.admin`.
```
timingsystem.packs.eventadmin
timingsystem.packs.trackadmin
```

## All Permission Nodes
Below is a list of all permission nodes as of v1.9.

### General Permissions
```
timingsystem.reset

timingsystem.boat
timingsystem.boat.mode

timingsystem.settings
timingsystem.settings.shortname
timingsystem.settings.override

timingsystem.tag.create
timingsystem.tag.delete
timingsystem.tag.set.color
timingsystem.tag.set.item
timingsystem.tag.set.weight

timingsystem.shortname.others

timingsystem.scoreboard.set.maxrows
timingsystem.scoreboard.set.interval

timingsystem.color.set.named
timingsystem.color.set.hex
```

### Time Trial Permissions
```
timingsystem.timetrial.menu
timingsystem.timetrial.cancel
timingsystem.timetrial.random
```

### Track Permissions
```
timingsystem.track.menu
timingsystem.track.tp
timingsystem.track.info
timingsystem.track.reload
timingsystem.track.updateleaderboards

timingsystem.track.view.regions
timingsystem.track.view.locations
timingsystem.track.view.here
timingsystem.track.view.options
timingsystem.track.view.mytimes
timingsystem.track.view.times
timingsystem.track.view.alltimes
timingsystem.track.view.playerstats

timingsystem.track.delete.besttime
timingsystem.track.delete.alltimes

timingsystem.trackedit.delete.track
timingsystem.trackedit.move
timingsystem.trackedit.open
timingsystem.trackedit.timetrial
timingsystem.trackedit.weight
timingsystem.trackedit.tag
timingsystem.trackedit.type
timingsystem.trackedit.owner
timingsystem.trackedit.contributors
timingsystem.trackedit.info
timingsystem.trackedit.create
timingsystem.trackedit.view
timingsystem.trackedit.options
timingsystem.trackedit.boatutilsmode
timingsystem.trackedit.name
timingsystem.trackedit.item
timingsystem.trackedit.region
timingsystem.trackedit.location
```

### Event Permissions
```
timingsystem.event.list
timingsystem.event.info
timingsystem.event.start
timingsystem.event.finish
timingsystem.event.create
timingsystem.event.delete
timingsystem.event.select
timingsystem.event.spectate
timingsystem.event.sign
timingsystem.event.signothers
timingsystem.event.listsigns
timingsystem.event.reserve

timingsystem.event.set.track
timingsystem.event.set.signs

timingsystem.event.broadcast.clicktosign
timingsystem.event.broadcast.clicktoreserve
```

### Round Permissions
```
timingsystem.round.info
timingsystem.round.list
timingsystem.round.results
timingsystem.round.create
timingsystem.round.finish
timingsystem.round.delete
timingsystem.round.fillheats
timingsystem.round.removedrivers
```

### Heat Permissions
```
timingsystem.heat.quit
timingsystem.heat.list
timingsystem.heat.info
timingsystem.heat.results
timingsystem.heat.start
timingsystem.heat.finish
timingsystem.heat.load
timingsystem.heat.reset
timingsystem.heat.remove
timingsystem.heat.create
timingsystem.heat.removedriver

timingsystem.heat.set.laps
timingsystem.heat.set.pits
timingsystem.heat.set.startdelay
timingsystem.heat.set.timelimit
timingsystem.heat.set.maxdrivers
timingsystem.heat.set.driverposition
timingsystem.heat.set.reversegrid

timingsystem.heat.add.driver
timingsystem.heat.add.all

timingsystem.heat.sort.tt
timingsystem.heat.sort.random
```

### Race Permissions
```
timingsystem.race.join
timingsystem.race.leave
timingsystem.race.create
timingsystem.race.start
timingsystem.race.end
```

