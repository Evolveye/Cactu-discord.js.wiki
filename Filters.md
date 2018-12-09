## Basic filters information
Filters check a messages on your discord server. Nothing special.  
Every filter is defined in one array. For example:
```js
[
  { [/.*>{5,}.*/] () { // Send "Cactuses >>>>> Roses" on Discord channel
    $.message.channel.send(`${message}\nBut as you prefer`)
    $.message.delete()
  } },
  {
    [/^#cactus$/] () { // #cactus
      $.message.channel.send(`Me? 🌵`)
    },
    [/cactus/] () { // Or long message with "cactus" inside
      $.db.sendedCactuses++
    }
  }
]
```
Syntax it is not complicated. That's array of objects. Every object have a method, which is separate filter. A template looks like this:
```js
[
  { /* if */ [RegExp] () { /* code */ } },
  {
    /* if */ [RegExp] () { /* code */ },
    /* else if */ [RegExp] () { /* code */ },
    /* else if */ [RegExp] () { /* code */ }
  }
]
```

## Variables visible for filters code
Every filter is evaluated inside bot instance, so you can use only its properties/variables. These are for example:
 * `$.message`: Discord.Message instance (message with command from Discord server)
 * `$.bot`: CactuDiscordBot instance
 * `$.db`: Empty object - you can save inside that your data

[More about visible variables](https://github.com/PawelekS/Cactu-discord.js/wiki/Commands#variables-visible-for-commands-code)

## All is good but... How can I import filters to bot?
That's really easy! Type `<prefix>` and bot will return instruction.  
Send `<prefix> $ load filters` and attach the filters file.

You can use [that file](https://github.com/PawelekS/Cactu-discord.js/blob/master/example-filters.mjs) to load your first filters.