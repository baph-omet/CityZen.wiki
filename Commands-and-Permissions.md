# Commands and Permissions
Following are a list of CityZen commands. To view this list of commands in-game, type `/cityzen help` at any time.

## Command Syntax
We use a unified format for writing commands in text. Follow this guide to translate an in-text command to an in-game command.

* `/command` - The label for the command

* `argument` - An argument used for specifying a subcommand. Type it verbatim.

* `<variable>` - A required variable argument. Replace this with something that fits the condition inside the brackets

* `<variable...>` - A required variable that supports spaces

* `(variable)` - An optional variable argument. Replace this with something that fits the condition inside the parentheses. Will take on a value by default if not specified.

* `(variable...)` - Optional variable, supports spaces.

* `<this | that>` - Required choice between `this` and `that`

* `(this | that)` - Optional choice between `this` and `that`

## Player Commands
By default, the following commands are contained in the `cityzen.user` permission node and are enabled for all players. You may disable any of the following with permissions.

| Category | Permission | Command | Description | Restriction|
|:--------:|------------|---------|:-----------:|:----------:|
| **Basic** | _None_ | `/cityzen` | Show basic plugin info | _None_|
| **Basic** | _None_ | `/cityzen help (category)` | Show all useable commands by category | _None_|
| **Basic** | `cityzen.reputation` | `/reputation` | Show your reputation | _None_|
| **Basic** | `cityzen.passport` | `/passport` | Show all your Citizen data | _None_|
| **Basic** | _None_ | `/alert` | Show all your pending alerts and dismisses them | _None_|
| **City** | `cityzen.city.list` | `/city list` | List all cities that exist on this server | _None_|
| **City** | `cityzen.city.info` | `/city info (city)` | Show detailed information on the specified City | _None_|
| **City** | `cityzen.city.top` | `/city top (number) (reputation \| citizens \| age)` | Show top Cities with the specified criteria | _None_|
| **City** | `cityzen.city.visitors` | `/city visitors` | Show which players are currently located in your City | _None_|
| **City** | `cityzen.city.create` | `/city create <name>` | Found a new City | _None_|
| **City** | `cityzen.city.join` | `/city join <city>` | Join the specified City | _None_|
| **City** | `cityzen.city.leave` | `/city leave` | Leave your current City | _None_|
| **City** | `cityzen.city.alert` | `/city alert <message...>` | Sends an alert message to all members of your City | _None_|
| **City Management** | `cityzen.city.evict` | `/city evict <Citizen>` | Forcibly remove the specified Citizen from your City | Must be a City official|
| **City Management** | `cityzen.city.dissolve` | `/city dissolve` | Permanently deletes your City | Must be a Mayor|
| **City Management** | `cityzen.city.accept` | `/city accept <Citizen>` | Accept the request to join your city of the specified Citizen | Must be a City official|
| **City Management** | `cityzen.city.deny` | `/city deny <Citizen>` | Deny the request to join your city of the specified Citizen | Must be a City official|
| **City Management** | `cityzen.city.ban` | `/city ban <Citizen>` | Block the specified Citizen from joining your City or sending join requests | Must be a City official|
| **City Management** | `cityzen.city.pardon` | `/city pardon <Citizen>` | Remove the specified Citizen from your City's banlist | Must be a City official|
| **City Management** | `cityzen.city.banlist` | `/city banlist (page)` | Show Citizens banned from joining your City | Must be a City official|
| **City Management** | `cityzen.city.deputy.add` | `/city deputy add <Citizen>` | Promotes a Citizen of your City to a Deputy | Must be a Mayor|
| **City Management** | `cityzen.city.deputy.remove` | `/city deputy remove <Citizen>` | Demotes the specified Deputy of your City | Must be a Mayor|
| **City Management** | `cityzen.city.deputy.list` | `/city deputy list` | Lists the Deputies of your City | _None_|
| **City Set** | `cityzen.city.set` | `/city set name <name...>` | Set a new name for your City | Must be a Mayor|
| **City Set** | `cityzen.city.set` | `/city set slogan <slogan...>` | Set a new slogan for your City | Must be a Mayor|
| **City Set** | `cityzen.city.set` | `/city set color <colorCode>` | Set a new color for the name of your City | Must be a Mayor|
| **City Set** | `cityzen.city.set` | `/city set maxPlotSize <size>` | Set the new max plot size for your City | Must be a Mayor|
| **City Set** | `cityzen.city.set` | `/city set minPlotSize <size>` | Set the new min plot size for your City | Must be a Mayor|
| **City Set** | `cityzen.city.set` | `/city set freeJoin <true \| false>` | Set whether or not any player can join your City | Must be a Mayor|
| **City Set** | `cityzen.city.set` | `/city set openPlotting <true \| false>` | Set whether or not any Citizen of your City can create Plots | Must be a Mayor|
| **City Set** | `cityzen.city.set` | `/city set wipePlots <true \| false>` | Toggle automatically wiping Plots in this City | Must be a Mayor|
| **City Set** | `cityzen.city.set` | `/city set mayor <Citizen>` | Change the Mayor of your City to a new Citizen | Must be a Mayor|
| **City Set** | `cityzen.city.set` | `/city set protection <level>` | Sets protection level of Plot buffers in your City | Must be a Mayor|
| **City Exclusion** | `cityzen.city.exclusion.mode` | `/city exclusion mode <blacklist \| whitelist \| none>` | Set the block exclusion mode of your City | Must be a Mayor|
| **City Exclusion** | `cityzen.city.exclusion.add` | `/city exclusion add <material>` | Add a material to the exclusion list for your City | Must be a Mayor|
| **City Exclusion** | `cityzen.city.exclusion.remove` | `/city exclusion remove <material>` | Remove a material from the exclusion list for your City | Must be a Mayor|
| **City Exclusion** | `cityzen.city.exclusion.list` | `/city exclusion list` | List all excluded materials for your City | _None_|
| **Citizen** | `cityzen.citizen.top` | `/citizen top (number) (reputation \| age) (City)` | List top Citizens with the specified criteria | _None_|
| **Citizen** | `cityzen.citizen.list` | `/citizen list` | Show a list of Citizens of your City | _None_|
| **Plot** | `cityzen.plot.info` | `/plot info` | Show information about the Plot in which you're standing | _None_|
| **Plot** | `cityzen.plot.select` | `/plot select` | Toggle Plot selection mode | _None_|
| **Plot** | `cityzen.plot.select` | `/plot pos1` | Select the first corner of a new Plot | _None_|
| **Plot** | `cityzen.plot.select` | `/plot pos2` | Select the second corner of a new Plot | _None_|
| **Plot** | `cityzen.plot.create` | `/plot create` | Create a new Plot from your selection | _None_|
| **Plot** | `cityzen.plot.move` | `/plot move <plotID>` | Move an existing Plot to your selection | _None_|
| **Plot** | `cityzen.plot.list` | `/plot list` | List all Plots you own | _None_|
| **Plot** | `cityzen.plot.available` | `/plot available` | List all open Plots in your City | _None_|
| **Plot** | `cityzen.plot.abandon` | `/plot abandon` | Remove yourself from ownership of the Plot in which you're standing | _None_|
| **Plot** | `cityzen.plot.delete` | `/plot delete` | Delete the Plot in which you're standing | _None_|
| **Plot Management** | `cityzen.plot.invite` | `/plot invite <Citizen>` | Invite the specified Citizen to be an owner of this Plot | _None_|
| **Plot Management** | `cityzen.plot.accept` | `/plot accept` | Accepts a Plot invitation | _None_|
| **Plot Management** | `cityzen.plot.deny` | `/plot deny` | Denies Plot invitation | _None_|
| **Plot Management** | `cityzen.plot.claim` | `/plot claim` | Claim the Plot in which you're standing if it's available | _None_|
| **Plot Management** | `cityzen.plot.buy` | `/plot buy` | Buy the Plot in which you're standing if it's for sale | Economy must be enabled|
| **Plot Management** | `cityzen.plot.price` | `/plot price` | Check the price of the Plot in which you're standing | Economy must be enabled|
| **Plot Management** | `cityzen.plot.price.set` | `/plot price set <amount>` | Set the price of a Plot you own | Economy must be enabled|
| **Plot Management** | `cityzen.plot.modifyowners` | `/plot addowner <Citizen>` | Set owner of a Plot you own | _None_|
| **Plot Management** | `cityzen.plot.modifyowners` | `/plot removeowner <Citizen>` | Remove owner of a Plot you own | _None_|
| **Plot Management** | `cityzen.plot.setprotection` | `/plot setprotection <level>` | Set the protection level of a Plot you own | _None_|
| **Plot Management** | `cityzen.plot.wipe` | `/plot wipe` | Wipe the plot in which you're standing | _None_|
| **Rewards** | `cityzen.rewards.list` | `/cityzen rewards list` | List all registered rewards | _None_|

## Admin Commands
The following commands are admin-only commands. By default, these commands are enabled in the `cityzen.admin` permission node, and are enabled for OP's. Most of these are simply admin versions of above commands, such as being able to execute commands on other users or Cities.

| Category | Permission | Command | Description | Restriction|
|:--------:|------------|---------|:-----------:|:----------:|
| **Basic** | `cityzen.reload` | `/cityzen reload` | Reload config files from disk | _None_|
| **Basic** | `cityzen.save` | `/cityzen save` | Save changes to config files | _None_|
| **Basic** | `cityzen.reputation.others` | `/reputation (Citizen)` | Show the reputation of the specified Citizen | _None_|
| **Basic** | `cityzen.passport.others` | `/passport (Citizen)` | Show all the Citizen data for the specified Citizen | _None_|
| **City** | `cityzen.city.visitors.others` | `/city visitors <City>` | Show which players are currently located inside the specified City | _None_|
| **City** | `cityzen.city.deputy.list.others` | `/city deputy list <City>` | Lists all deputies of the specified City | _None_|
| **City** | `cityzen.city.alert.others` | `/city alert <message...> <City>` | Sends an alert message to all members of the specified City | _None_|
| **City Management** | `cityzen.city.dissolve.others` | `/city dissolve <City>` | Permanently delete the specified City | _None_|
| **City Management** | `cityzen.city.ban.others` | `/city ban <Citizen> <City>` | Block the specified Citizen from joining the specified City or sending join requests | _None_|
| **City Management** | `cityzen.city.pardon.others` | `/city pardon <Citizen> <City>` | Remove the specified Citizen from the banlist of the specified City | _None_|
| **City Management** | `cityzen.city.banlist.others` | `/city banlist (page) <City>` | Show Citizens banned from joining the specified City | _None_|
| **City Management** | `cityzen.city.deputy.add.others` | `/city deputy add <Citizen> <City>` | Promotes a Citizen of the specified City to a Deputy | _None_|
| **City Management** | `cityzen.city.deputy.remove.others` | `/city deputy remove <Citizen> <City>` | Demotes the specified Deputy of the specified City | _None_|
| **City Management** | `cityzen.city.deputy.list.others` | `/city deputy list <City>` | Lists the Deputies of any City | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set name <name...> <City>` | Set a new name for the specified City | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set slogan <slogan...> <City>` | Set a new slogan for the specified City | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set color <colorCode> <City>` | Set a new color for the name of the specified City | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set maxPlotSize <size> <City>` | Set the new max plot size for the specified City | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set minPlotSize <size> <City>` | Set the new min plot size for the specified City | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set freeJoin <true \| false> <City>` | Set whether or not any player can join the selected City | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set openPlotting <true \| false> <City>` | Set whether or not any Citizen of the specified City can create Plots | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set wipePlots <true \| false> <City>` | Toggle automatically wiping Plots in the specified City | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set mayor <Citizen> <City>` | Change the Mayor of the specified City to a new Citizen | _None_|
| **City Set** | `cityzen.city.set.others` | `/city set protection <level> <City>` | Sets protection level of Plot buffers in the specified City | _None_|
| **City Exclusion** | `cityzen.city.exclusion.mode.others` | `/city exclusion mode <blacklist \| whitelist \| none> <City>` | Set the block exclusion mode of the specified City | _None_|
| **City Exclusion** | `cityzen.city.exclusion.add.others` | `/city exclusion add <material> <City>` | Add a material to the exclusion list for the specified City | _None_|
| **City Exclusion** | `cityzen.city.exclusion.remove.others` | `/city exclusion remove <material> <City>` | Remove a material from the exclusion list for your City | _None_|
| **City Exclusion** | `cityzen.city.exclusion.list.others` | `/city exclusion list <City>` | List all excluded materials for the specified City | _None_|
| **Citizen** | `cityzen.citizen.list.others` | `/citizen list <City>` | Show a list of Citizens of the specified City | _None_|
| **Citizen** | `cityzen.citizen.changerep` | `/citizen setrep <Citizen> <value>` | Set the reputation of the specified Citizen | _None_|
| **Citizen** | `cityzen.citizen.changerep` | `/citizen addrep <Citizen> <value>` | Increase the reputation of the specified Citizen | _None_|
| **Citizen** | `cityzen.citizen.changerep` | `/citizen subrep <Citizen> <value>` | Decrease the reputation of the specified Citizen | _None_|
| **Citizen** | `cityzen.citizen.remove` | `/citizen remove <Citizen>` | Delete the record of the specified Citizen | _None_|
| **Citizen** | `cityzen.citizen.addplots` | `/citizen addplots <Citizen> <amount>` | Increase the number of plots this Citizen can own | _None_|
| **Citizen** | `cityzen.citizen.setplots` | `/citizen setplots <Citizen> <amount>` | Set the number of plots this Citizen can own | _None_|
| **Plot** | `cityzen.plot.list.others` | `/plot list <Citizen>` | List all Plots owned by the specified Citizen | _None_|
| **Plot** | `cityzen.plot.available.others` | `/plot available <City>` | List all open Plots in the specified City | _None_|
| **Plot** | `cityzen.plot.delete.others` | `/plot delete` | Delete any Plot in which you're standing | _None_|
| **Plot Management** | `cityzen.plot.price.set.others` | `/plot price set <amount>` | Set the price of any Plot | Economy must be enabled|
| **Plot Management** | `cityzen.plot.modifyowners.others` | `/plot addowner <Citizen>` | Set owner of any Plot | _None_|
| **Plot Management** | `cityzen.plot.modifyowners.others` | `/plot removeowner <Citizen>` | Remove owner of any Plot | _None_|
| **Plot Management** | `cityzen.plot.setprotection.others` | `/plot setprotection <level>` | Set the protection level of any Plot | _None_|
| **Rewards** | `cityzen.rewards.list.others` | `/cityzen rewards list (Citizen \| City)` | Show all rewards earned by a certain Citizen or City | _None_|
| **Rewards** | `cityzen.rewards.add` | `/cityzen rewards add <Citizen \| City> <initialRep> <intervalRep> <isBroadcast> <command...>` | Add a new reward. | _None_|
| **Rewards** | `cityzen.rewards.message` | `/cityzen rewards message <index> <message...>` | Set a message to be broadcast when a reward is disbursed. | _None_|
| **Rewards** | `cityzen.rewards.remove` | `/cityzen rewards remove <index>` | Remove a specified reward | _None_|
