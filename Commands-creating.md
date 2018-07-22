## Basic commands information
All commands are defined in one object. The simplest object seems like that:
```js
const commands = {
  prefix: `cc!`,
  commandsMessenger( title, description ) {
    message.channel.send( { embed: {
      color: 0x00A000,
      title,
      description
    } } )
  },
  structure: {}
}
```
Above was showed onyl required parameters/method:
 * `prefix`: Commands prefix
 * `commandsMessenger`: Method used to send messages by the bot (help information for example)  
   `message` is discord.client `onmessage` event callback parameter. Why is this working? Look at [here](#variables-visible-for-commands-code).
 * `structure`: Defined commands. More information below.

Containing the commands inside another file is recommended. For example, that file can looks like that:
```js
// ./commands.mjs

export default {
  /* data */
}
```

## Commands structure
The structure may contains `scopes` and `commands`.
```js
const structure = {
  scopeA: {
    scopeAA: {
      roles: `Owner`,
      desc: `A command only`,

      commandNameA( /* data */ ) { /* code */ }
    },

    commandNameB( /* data */ ) { /* code */ },
    commandNameC( /* data */ ) { /* code */ }
  },

  commandNameD( /* data */ ) { /* code */ }
}
```
 * *scope*: Namespace for commands.  
   When you will want use `commandNameA` on the Discord, you will need to write `prefix scopeA scopeAA commandNameA`.
 * *commands*: That's a command, nothing much.

### Scope data
Every scope can have two properties.
 * `roles`: String or array of rolename(s) (not IDs) on your Discord server.
 * `desc`: Description of the scope.

**Note**: Roles may contains a `Owner` value for server owner and a `Anyone` value for everybody.

### Command syntax
What does `commandName( /* data */ ) { /* code */ }` means? What is the data and code?
 * *data*: It is not standard parameters! This is information for commands parser. Any parameter isn't required.  
   Example data:
   ```js
   commandName(
     params: Object = { firstParamName:/template/, secondParamName:/template/, nParamName:/template/ },
     roles: String | Array = `Rolename(s) (not IDs) on your Discord server`,
     desc: String = `Command description`
   ) { /* code */ }
   ```
 * *code*: Standard JavaScript code.

#### Types of `params`
You can create 2 types of parameters, in 2 variations. In total, you can create 4 forms of parameters.
 1. **Required parameter**: `param: /regular expression/`, normal regular expression
 2. **Optional parameter**: `param: "/regular expression/"`, regular expression like a string
 3. **Required any string of characters**: `param: "!!!"`, three exclamation marks
 4. **Optional any string of characters**: `param: "..."`, three dots

#### Example
```js
praise(      /* required */    /* optional */   /* required rest*/
  params = { what:/sun|moon/, howManyTimes:`/\d+/`, praise:`!!!` },
  roles = `Peasant`,
  desc = `Praise the sun (or moon)`
) {
  if (!user.praisePoints)
    user.praisePoints = 0

  user.praisePoints++
}
```

## Own bot messages
You can translate messages to your native language, or set own crazy message by `myLang` property inside command object.

```js
export default {
  prefix: `cc!`,
  myLang: {
    optionalParam: `Optional parameter`
    restTypeParam: `Any string of characters`
    deepestScope: `Subset of commands`
    noCommand: `Command which don't exists`
    noParam: `Not writed required parameters`
    badParam: `Not valid parameter`
    badRole: `User have bad role`
    help: `Commands help title`
  },
  [...]
}
```

## Prefix settings
What is that? Mhmm...  
Many bots have a traditional prefix. Here it is not. Look:  
 * `loosePrefix: false` traditional version:  
   `cc!function` or `cc!scope function` or `/kill`
 * `loosePrefix: true` default:  
   `cc! function` or `cc! scope function` or `/ kill`

```js
export default {
  prefix: `cc!`,
  loosePrefix: Boolean,
  [...]
}
```

## Variables visible for commands code
Every command is evaluated inside bot instance, so you can use only its properties/variables. These are for example:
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
import commands from "./commands.mjs"

const Cactu = new CactuDiscordBot( { commands, token:`secret` } )
Cactu.cache.myVar = 1
Cactu.cache.myNamespace = {}
Cactu.cache.myNamespace.txt = `hello`
```
```js
// ./commands.mjs

export default {
  prefix: `cc!`,
  commandsMessenger( title, description ) { /* bad code here! */ },
  structure: {
    myFunc() {
      message.reply( cache.myNamespace.txt )
    }
  }
```