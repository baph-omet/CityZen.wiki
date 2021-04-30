A **Plot** is a protected area of land that belongs to a City. Plots are owned by Citizens and define the physical area of the City. They have configurable properties that can be edited by their owner or city officials.

# Description
A Plot is a rectangular area in the XZ plane that includes the entire build height in that area. All the area inside the Plot is protected from interference from other players.

# Owners
Typically, the owner of a plot is the Citizen who created it. However, this is not always the case. Some Cities may only allow Deputies and the Mayor to place plots, then Citizens have to claim or buy the plots in order to own them. A plot owner may do the following:
- Invite another Citizen to become an owner of the plot
- Set the selling price of the plot
- Abdicate their ownership of the plot
- Move their plot
- Wipe their plot
- Change the protection level of their plot

A plot may have any number of owners, each with the exact same access to these abilities, so exercise caution before inviting someone to your plot! City officials and admins also have access to these properties, as well as administrative-level abilities such as deleting the plot and managing owners.

However, a Citizen cannot own unlimited Plots. A Citizen's maximum number of plots is a property of their Citizen record, and can be incremented or decremented by commands. Co-owning a plot with another citizen counts towards the maximum plot amount for _both_ citizens. You will not be able to create, buy, claim, join, or be added to another plot if you have reached your limit.

# Size
The size of a Plot is bounded by certain factors. It may not exceed the maximum plot size for its City or the server, it must not be smaller than the minimum plot size for its City or the server, and no side of the Plot can be larger than the server-defined maximum (all these settings are available in `config.yml`).

The size factor used in configurations is a measure of the side of a square plot with similar area. This means that if the max plot size for the server is 16, there cannot be a square plot with a side wider than 16 or a rectangular plot with an area larger than 256 blocks (16 blocks squared). This area is of course the Plot's cross-sectional area in the XZ plane.

# Buffer
Every Plot has a buffer area around it that is considered part of the Plot's City. The buffer extends a set number of blocks from the Plot's borders in each direction. The number of blocks is defined in `config.yml`. This area uses the City's protection level and typically is not available to build in.

# Protection
The protection for a Plot defines which groups of Citizens are allowed to build inside the plot. Plot owners, City Officials, and Admins can choose one of the following protection levels for each plot:
- `PROTECTED`: Only owners of this plot, City Officials, and Admins can build here
- `COMMUNAL`: Admins and any Citizen of this City can build here
- `PUBLIC`: Any Citizen can build here (not recommended)

If a Citizen does not have build access in a plot, they are barred from the following actions:
- Breaking or placing blocks
- Destroying paintings, item frames, and other such entities
- Opening chests and other containers
- Damaging passive mobs

Furthermore, the following events will be denied:
- Block damage from entities (such as creeper explosions)
- Aggressive mob spawning