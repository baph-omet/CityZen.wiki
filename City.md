# Description
A City is a collection of Citizens and Plots. Each City has a number of different properties, including a name, a slogan, and its own Mayor.

# Properties
Each City has its own properties, and the Mayor of each City can set the properties as they see fit.

## Mayor
The Mayor of the City is the sole Citizen in charge of keeping the City in line. The Mayor is the only player with the ability to change the properties of their City, freely create Plots, manage members, and are able to freely build anywhere in the City (aside from players with the `cityzen.admin` permission). They are able to abdicate their position at any time by appointing another Citizen as the Mayor.

### Abilities
The Mayor of a City can perform the following tasks in their City:
- Appoint a new Mayor
- Change any City property with the `/city set ...` command
- Promote and Demote Deputies
- Change the City's Exclusion policy
- Manage the City's Exclusion list
- Respond to join requests
- Evict Citizens
- Build anywhere within the City
- Freely create Plots
- Manage any Plot
- Ban and Pardon Citizens from the City
- Delete the City

## Deputies
A City may have any number of Deputies. Deputies are Citizens with partial mayoral ability and assist the Mayor with City management.

### Abilities
A Deputy of a City can perform the following tasks in their City:
- Change the City's Exclusion policy
- Manage the City's Exclusion list
- Respond to join requests
- Evict Citizens
- Build anywhere within the City
- Freely create Plots
- Manage any Plot

## Appearance
The Mayor of a City can alter the following properties to customize how their City appears to others in commands:
- **Name**: The name of a City is one of its most important properties. The name of a City can be whatever the Mayor desires (within reason). Names must start with a letter and contain fewer than 50 characters. Furthermore, server admins may choose to set strings that are blocked in City names. In which case, a City may not contain one of these strings. Examples: "_MegaTown_," "_New New York_," "_Townsville_," etc.
- **Color**: The color is one of Bukkit's color codes that is used to color the City's name when shown in chat. Any Bukkit color or format code will work.
- **Slogan**: The slogan of a City is a short phrase that embodies the spirit of the City. It follows the same rules as the City name, however it may be up to 99 characters in length.

## Other Properties
The Mayor of a City can alter the following properties to customize how their City functions:
- **MaxPlotSize**: (default: server-wide setting) The Max Plot Size of a City is a factor of how large a Plot can possibly be. This number squared is the maximum possible cross-sectional area a plot may have (in the XZ plane). Essentially, a square Plot may not have a larger side than this number, however a rectangular Plot can if it maintains a similar area. For instance, if the Max Plot Size is 16, a 16x16 Plot would be allowed, as well as a 32x8 and a 10x10. There is also a server-wide Max Plot Size that must not be exceeded.
- **MinPlotSize**: (default: server-wide setting) Similar to the above, however a Plot must be larger than this factor. There is also a server-wide Min Plot Size.
- **FreeJoin**: (default: `false`) FreeJoin controls whether or not any Citizen is allowed to join the City. If this is set to `true`, a Citizen can join at any time by typing `/city join <City>`. If this is set to `false`, when a Citizen attempts to join, the City receives a join request which must be approved or denied by a City official.
- **OpenPlotting**: (default: `true`) OpenPlotting controls whether or not regular Citizens of this City can create their own Plots. If set to `true`, any Citizen of this City can create a Plot at any time if they otherwise could, and Plots without an owner will be automatically deleted. If this is set to `false`, only City officials can place plots and empty Plots will remain and be claimable by other Citizens.
- **WipePlots**: (default: `true`) WipePlots controls whether or not Plots in this City are automatically wiped. If set to `true`, Plots will be automatically wiped when they are created and when they are deleted. If set to `false`, blocks in Plots will be untouched when Plots are created or deleted.

## Protection
(Default: `PROTECTED`) Mayors of Cities can select one of three protection levels for their City. This protection only affects Plot buffers, or the area between Plots. All Plots are PROTECTED by default.
* `PROTECTED`: Only City officials can build in this area
* `COMMUNAL`: Only Citizens of this City can build in this area
* `PUBLIC`: Any player can build in this area (not recommended)

Furthermore, all Cities are protected from hostile mob spawns inside the City.

# Reputation
Each City also has its own Reputation. This reputation is the sum of the reputations of all of its Citizens. Because of this, Cities are encouraged to court highly-reputable players and keep their Citizens happy above all.
## Rewards
When a City's maximum Reputation hits certain thresholds (as defined by the server owner in `rewards.yml`), rewards will be distributed to each of its Citizens.