## First run
Firstly, you need to import a bot class.
Secondly, you have to create a bot instance.
Thirdly... nothing. Now your bot should work, just run the file by `node app.js` command

**Note**: If you have Node.js 12.x or previus, you have to use `--experimental-modules` flag to run the file  
`node --experimental-modules app.js`

You can look at example files in */example_config* directory (or click on below links)
 * [Minimal config](https://github.com/Evolveye/Cactu-discord.js/blob/master/example_config/index-minimal.js) - If you just want to run the bot - use that.
 * [Standard config](https://github.com/Evolveye/Cactu-discord.js/blob/master/example_config/index.js) - If you want to set own prefix, spam detecting, cutom variables - use that.
 * [Extended CactuBot program](https://github.com/Evolveye/Cactu-discord.js/blob/master/example_config/index-spy_presence.js) - If you want to spy your friends - use that.

## Configuration
Full set of options (still like nothing, lol):
```js
const config = {
  token: String, // Only one required property. Others are optional
  prefix: String,
  spaceAfterPrefix: Boolean,
  spamConfig: {
    interval: Number,
    points: Number
    roleId: String,
  },
  evalVars: {
    /* Anything you want */
  }
}
```

So now it`s time to describe every property:
 * `token`: Discord app token. You can find it on Discord developer page
 * `prefix`: Prefix for bot commands
 * `spaceAfterPrefix`: Do you want space after prefix? (`prefix!cmd` or `prefix! cmd`)
 * `spamConfig:`: Settings for spam prevent
   * `interval`: How often spammer have to write messages to get the spam point? (miliseconds)
   * `points`: How many points spammer have to have to get the spammer role?
   * `roleId`: Id of the role, which spammer get after rich `points` count of spam points
 * `evalVars`: Scope for your own variables, which will be available in commands and filters files under $[ property ]

## Example
```js
// app.mjs

import CactuDiscordBot from "cactu-discord.js"

new CactuDiscordBot( {
  token: ` == secret == `,
  prefix: `cc!`,
  spamConfig: {
    roleId: `463646892388122625`,
    interval: 2000,
    points: 10
  },
} )
```

## Do you want use pure Discord client?
No problem! Look at that:
```js
const Cactubot = new CactuDiscordBot( { token } )

Cactubot.client.on( `message`, message => console.log( ` Log:`, message.content ) )
```
As you can see, `client` property is normal Discord client instance!