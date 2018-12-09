## First run
Firstly, you need to import a bot class.
Secondly, you have to create a bot instance
```js
// app.mjs

// Firstly:
import CactuDiscordBot from "cactu-discord.js"

// Secondly:
new CactuDiscordBot( { token:`/-secret-/` } )
                          /* ^- configuration object */
```

That's it! Your bot is working but... it does nothing.  
Let's improve the configuration object.

## More options than nothing. Configuration object
Full set of options (still like nothing, lol):
```js
const config = {
  prefix: String,
  spaceAfterPrefix: Boolean,
  spamConfig: {
    interval: Number,
    points: Number
    roleId: String,
  }
  token: String, // Only one required property
}
```

So now it`s time to describe every `config` property:
 * `prefix`: Prefix for bot commands
 * `spaceAfterPrefix`: Do you want space after prefix? (`prefix!cmd` or `prefix! cmd`)
 * `spamConfig: {}`: Settings for spam prevent
   * `interval`: How often spammer have to write messages to get the spam point? (miliseconds)
   * `points`: How many points spammer have to have to get the spammer role?
   * `roleId`: Id of the role, which spammer get after rich `points` count of spam points
 * `token: ""`: Discord app token. You can find it on Discord developer page

## Example
`node --experimental-modules "./app.mjs"`  

```js
// app.mjs

import CactuDiscordBot from "cactu-discord.js"

new CactuDiscordBot( {
  prefix: `cc!`,
  spamConfig: {
    roleId: `463646892388122625`,
    interval: 2000,
    points: 10
  },
  token: `This is my own information`
} )
```

## Do you want use pure Discord client?
No problem! Look at that:
```js
const Cactubot = new CactuDiscordBot( {token} )

Cactubot.client.on( `message`, message => console.log( ` Log:`, message.content ) )
```
As you can see, `client` property is normal Discord client instance!