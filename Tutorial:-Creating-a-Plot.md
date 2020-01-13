One of the main parts of CityZen involves creating a Plot in your City to protect your builds. A City doesn't necessarily _need_ to have any Plots, but that's kind of the whole point, isn't it?

# Requirements
Before you begin creating your plot, you'll need to meet the following requirements.

## Player Requirements

1. You must be a Citizen of a City. If you are not, you must join or create a City before proceeding.

2. You must not have reached your Plot limit. Citizens can only have a set number of Plots (which may increase through commands). At no time can you have more than this number of plots, including Plots of which you have joint ownership.

3. Your City must not be at maximum Plot Density. All Cities on the server must abide by the `plotDensity` property in `config.yml`. This property defines the maximum number of plots a City can have per Citizen. The default value is `2.0`, meaning all cities can have a maximum of 2 plots per citizen, on average. For example, if a city has 7 Citizens, there could be no more than 14 plots in the city. It's up to City officials to help keep plot counts balanced between players.

4. Your City must have **OpenPlotting** enabled. If this property is enabled, any Citizen in the City can place plots, however if it is disabled, only city officials can place plots. If you are a City Official, ignore this requirement.

## Plot Requirements
There are certain restrictions for Plots that must be met for one to be created, in addition to the above requirements.

1. The Plot size must be larger than the **minPlotSize** and smaller than the **maxPlotSize** for your City and for the Server (the server-wide setting takes priority). Remember, your plot's size is the square root of its area. The default maxPlotSize is `16`, meaning no plot can have an area greater than 256 blocks. If your plot is a MegaPlot, it can ignore the **maxPlotSize**, but must be less than the server-wide **maxMegaPlotSize**.

2. The Plot must be in the same world as the rest of the City.

3. The Plot must not overlap another Plot or the boundaries of another City. The Plot must be near another Plot of the same City and not adjacent to a plot of another City. The plot's buffer must overlap or be directly adjacent to a buffer of another plot in the City. See the [Plot page](https://github.com/griffenx/CityZen/wiki/Plot) for an explanation of Plot Buffers.

# Process
Ok, everything above look good? Looks like you're ready to create your Plot. Find the location you want for your Plot and do the following:

1. Type `/plot select` to enable Plot selection mode.

2. Move to one corner of where you want your Plot to be and type `/plot pos1` to select the first corner.

3. Move to the far corner of where you want your plot to be and type `/plot pos2` to select the second corner.

4. You can set the positions as many times as you want until you have them where you want them. When you're ready to commit, type `/plot create` to create a new Plot at your location. If everything went smoothly, you should have a fresh new Plot at your feet. If not, CityZen will let you know what you did wrong.

Now that you have your plot set up, you can start building in it and customize some of its properties. Head to the [Commands and Permissions](https://github.com/griffenx/CityZen/wiki/Commands-and-Permissions) page to see all the commands you can do, or type `/cityzen help plot management` in game to see how you can use your new Plot.