Rewards are a way to encourage players to collect reputation by performing server tasks and getting involved in CityZen. Rewards are highly configurable and versatile.

## Description
At their core, a reward is simply a command run when a Citizen or City's maximum reputation hits a certain threshold. This can be literally any command you can think of that is executable by the console, as CityZen will pass the command as a string to the server when the reward is executed.

## Properties
Each reward has the following properties that can be set on creation via command or edited at any time in `rewards.yml`.
* `ID` - A unique number starting at 0 that identifies this reward.
* `type` - Either `p` for Citizen (player) rewards or `c` for City rewards
* `initialRep` - When a Citizen or City's max reputation (depending on the type) reaches this value, the reward will be distributed. Should be greater than 0 in most cases.
* `intervalRep` - If this is set greater than 0, this reward will be given once every time a target's reputation reaches a certain interval past the initial reputation. For example, if initialRep is 200 and intervalRep is 50, targets will get the reward at 200 rep, 250 rep, 300 rep, 350 rep, etc. If you don't want this reward to ever repeat, just set this value to 0 or less.
* `isBroadcast` - Boolean value, determines whether or not this reward's message is broadcast to the entire server when distributed. Set to `true` to enable broadcasting and `false` to only send the message to the target. For Cities, the target is each resident.
* `command` - The command to execute for this reward. The initial `/` is not necessary. You can use some set variables, defined below.
* `message` - The message to display when this reward is sent. If this value is missing, the reward will be sent silently, regardless of `isBroadcast` setting.

### Variables
When setting the command or message of a reward, you can use certain variables to represent certain values. For instance, you can use the `%p` variable to represent the name of the player for whom the command is run.
* `%p` - The username of the player for whom the command is run (ignored for City rewards)
* `%r` - The reputation of the target
* `%f` - Chat-formatted name of the affiliated City
* `%c` - Unformatted name of the affiliated City
* `%i` - Internal name of the affiliated City

The way these work is that when the command or message is sent, these variables are replaced with their corresponding information. For example, if the command for a reward was set to `give %p diamond 1`, the command would be changed to `give iamvishnu diamond 1` if player `iamvishnu` earned the reward.

Messages can also include their own color/formatting codes if you want to make them look pretty. By default, they are displayed as plain white, so you are encouraged to set up your reward messages as you see fit.

It is important to note that in `rewards.yml` the information for each reward is stored as one long string separated by semicolons `;`. **Under no circumstances** should you use a semicolon in any part of your reward or it will be read as invalid.

## Worlds
Rewards can only be sent to players in allowed worlds. In `rewards.yml`, a list of world names can be specified where players can receive rewards. If a player is not in one of these worlds when they reach the reputation required for a reward, the reward will be saved and given to them when they enter a valid world.