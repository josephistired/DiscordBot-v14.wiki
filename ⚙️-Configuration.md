**If you have followed the [🖥️ Getting Started](https://github.com/josephistired/DiscordBot-v14/wiki/%F0%9F%8F%B3%EF%B8%8F-Prerequisites) guide, follow below!**

For this bot to run correctly you need to define some variables! By using your text editor, edit the following.


1. _Edit the config.json file in the Configuration folder._

```json
{
  "Token": "Place Your Token Here!",
  "DatabaseURL": "Place Your Database Url Here!"
}
```

2. _Edit the SlashCommand.js file in the Events/Interactions Folder_

```js
if (command.developer && interaction.user.id !== "Place Your Discord Account ID Here.")
```

_After completing the Configuration, please go to [💫 Running The Bot](https://github.com/josephistired/DiscordBot-v14/wiki/%F0%9F%92%AB-Running-The-Botn)!_
 