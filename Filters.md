## Basic filters information
Filters check a messages on your discord server. Nothing special.  
Every filter is defined in one array. For example:
```js
[
  { [/.*>{5,}.*/]() { // Send "Cactuses >>>>> Roses" on Discord channel
    $.message.channel.send(`${message}\nBut as you prefer`)
    $.message.delete()
  } },
  {
    [/^#cactus$/]() { // #cactus
      $.message.channel.send(`Me? 🌵`)
    },
    [/cactus/]() { // Or long message with "cactus" inside
      $.db.sendedCactuses++
    }
  }
]
```
Syntax it is not complicated. That's array of objects. Every object have a method, which is separate filter. A template looks like this:
```js
[
  { /* if */ [RegExp]() { /* code */ } },
  {
    /* if */ [RegExp]() { /* code */ },
    /* else if */ [RegExp]() { /* code */ },
    /* else if */ [RegExp]() { /* code */ }
  }
]
```

## Variables visible for filters code
Every filter is evaluated inside bot class (not instance). Officialy you can use only variables contained in `$`. That object is containing variables which you gave in initializing code and which was defined inside bot:
 * `$.message`: Discord.Message instance (message with command from Discord server)
 * `$.guildData`: Data of CactuBot contained for specified guild
 * `$.vars`: Empty object - you can save inside that your data
 * `$.evalCmd( "command")`: Method to evaluating commands
 * `$.sendStatus( "message", "ok|warn|error" )`: Send status to Discord channel

[More about visible variables](https://github.com/PawelekS/Cactu-discord.js/wiki/Commands#variables-visible-for-commands-code)

## How to import filters to bot
That's really easy! Type `<prefix>` and bot will return instruction.  
Send `<prefix> $ load filters` and attach the filters file.

You can look at the example usage on [repository homepage](https://github.com/Evolveye/Cactu-discord.js).