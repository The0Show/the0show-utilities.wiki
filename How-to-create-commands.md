Commands are seperate files in the `commands` folder. To create a command, create a new javascript file in the `commands` folder, and name it to the name of the command. I recommend copying the `ping.js` code, as I find it a good starting point for making new commands.
### Command Fields
`name`: The command name. This is how users will run your command.
<br>`description`: The command description. This is used in the help command.
<br>`aliases`: Other names for your command. Users can use these other names to run your command instead of the main name.
<br>`args`: This tells the command handler that arguments are reqiured for your command. This is not required to use `usage`.
<br>`usage`: Show how to use your command. This appears in the help command, or when someone doesn't use your command correctly.
<br>`guildOnly`: If this is set to `true`, this command cannot be run in DMs.
<br>`cooldown`: This tells the command handler how many second a user has to wait to use your command again.
<br>`userPermissions`: This tells the command handler what permissions the user needs to run your command. You can [read the documentation](https://discord.com/developers/docs/topics/permissions#permissions-bitwise-permission-flags) for the list of permission flags.
<br><br>
### Using Async Functions
You may have realized that using `await` throws an error for not using an async function. In order to use async functions, create a new async function above `modules.export`. An example can be found in the [ping command.](https://github.com/The0Show/the0show-utilities/blob/main/commands/ping.js)
