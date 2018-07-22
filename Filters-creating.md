## Basic filters information
Filters check a messages on your discord server. Nothing special.  
Every filter is defined in one array. For example:
```js
const filters = [
  { [/.*>{5,}.*/] () { // Send "Cactuses >>>>> Roses" on Discord channel
    message.channel.send(`${msg}\nBut as you prefer`)
    message.delete()
  } },
  {
    [/^#cactus$/] () { // #cactus
      message.channel.send(`Me? 🌵`)
    },
    [/cactus/] () { // Or long message with "cactus" inside
      cache.sendedCactuses++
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
 * `this`: CactuDiscordBot instance
 * `this.filters`: Filters instance
 * `this.commands`: Commands instance
 * `config`: CactuDiscordBot configuration object
 * `spamConfig`: config.spamConfig
 * `bot`: Discord.Client instance
 * `user`: cached current message.author data
 * `cache`: CactuDiscordBot cache
   Cache variable is almost empty namespace. That's a good place for commands variables, which need to be cached.
   For example: cache.command_varName = 1

This is a good place for tell you how you can use own data inside commands. The example will tell it:
```js
// ./app.mjs

import CactuDiscordBot from "cactu-discord.js"
import filters from "./filters.mjs"

const Cactu = new CactuDiscordBot( { commands, token:`secret` } )
Cactu.cache.myVar = 1
Cactu.cache.myArrayOfVars = []
Cactu.cache.myArrayOfVars.push( 1, 2, 3 )
```
```js
// ./filters.mjs

export default [
  { [/userVariables/] () { message.reply( cache.myNamespace.join( `, ` ) ) }
]
```