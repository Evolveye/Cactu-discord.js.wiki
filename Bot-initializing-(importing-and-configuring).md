## First run
Firstly, you need to import a bot class.
Secondly, you have to create a bot instance
```js
// app.mjs

// Firstly:
import CactuDiscordBot from "cactu-discord.js"

// Secondly:
new CactuDiscordBot( { token:`secret` } )
                          /* ^- configuration object */
```

That's it! Your bot is working but... it does nothing.  
Let's improve the configuration object.

## More options than nothing. Configuration object
Full set of options:
```js
const config = {
  filters: Array,
  commands: Object,
  spamConfig: {
    interval: Number,
    points: Number
    roleId: String,
  }
  token: String, // Only one required property
}
```

So now it`s time to describe every `config` property:
 * `token: ""`: Discord app token. You can find it on Discord developer page
 * `filters`: Filters - more informations [here](https://github.com/PawelekS/Cactu-discord.js/wiki/Filters-creating)
 * `commands`: Commands - more informations [here](https://github.com/PawelekS/Cactu-discord.js/wiki/Commands-creating)
 * `spamConfig: {}`: Settings for spam prevent
   * `interval`: How often spammer have to write messages to get the spam point? (miliseconds)
   * `points`: How many points spammer have to have to get the spammer role?
   * `roleId`: Id of the role, which spammer get after rich `points` count of spam points

## Example
`node --experimental-modules "./app.mjs"`  
If you haven't `./commands.mjs` and `./filters.mjs` files, go to next wiki pages

```js
// app.mjs

import CactuDiscordBot from "cactu-discord.js"
import commands from "./commands.mjs"
import filters from "./filters.mjs"

new CactuDiscordBot( {
  filters,
  commands,
  spamConfig: {
    roleId: `463646892388122625`,
    interval: 2000,
    points: 10
  },
  token: `This is my own information`
} )
```