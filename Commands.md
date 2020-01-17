## Basic commands information
Every server with bot have own commands file. The simplest commands file seems like that:
```js
({ structure:{} })
```
Above was showed only required data. `Structure` is containing functions like commands. More information below.

## Commands structure
The structure may contains `scopes` and `commands`.
```js
( { structure: {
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
} } )
```
 * *scope*: Namespace for commands.  
   When you will want to use `commandNameA` on the Discord, you will need to write:  
   `prefix scopeA scopeAA commandNameA`.
 * *commands*: That's a command - standard JavaScript method, but with modified parameters list.

### Scope data
Every scope can have two fields.
 * `roles`: String or array of rolename(s) (not IDs) on your Discord server.
 * `desc`: Description of the scope.

**Note**: Roles may contains a `Owner` value for server owner and a `Anyone` (same like without `roles` field) value for everybody.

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
   You can use `p` instead of `params`, `r` instead of `roles`, and `d` instead of `desc`
 * *code*: Standard JavaScript code. Here you can use variables defined in `params`.

#### Types of `params`
You can create 2 types of parameters, in 2 variations. In total, you can create 4 forms of parameters.
 1. **Required parameter**: `param: /regular expression/`, normal regular expression
 2. **Optional parameter**: `param: "/regular expression/"`, regular expression like a string
 3. **Required any string of characters**: `param: "!!!"`, three exclamation marks
 4. **Optional any string of characters**: `param: "???"`, three dots

#### Example
```js
praise( /* required */   /* optional */        /* required rest*/
  p = { what:/sun|moon/, howManyTimes:`/\d+/`, praise:`!!!` },
  r = `Peasant`,
  d = `Praise the sun (or moon)`
) {
  if (!$.praisePoints)
    $.praisePoints = 0

  $.praisePoints++
}
```

## Own bot messages
You can translate messages to your native language by `myLang` field inside command object.

```js
( {
  myLang: {
    err_invalidCommand: `That command have invalid code!`,
    err_noCommand: `Command doesn't exists`,
    err_badParam: `Not valid parameter`,
    err_noParam: `You didn't write required parameters`,
    err_badRole: `You don't have permissions to use that!`,
    help: `Help for a syntax of the specified command`,
    help_rest: `Any string of characters`,
    help_scope: `Subset of commands`,
    help_optional: `Optional parameter`,
    $_loadSucces: `File has been loaded`,
    $_loadFail: `Wrong file data!`
  },
  strcuture: {}
} )
```

## Variables visible for commands code
Every command is evaluated inside bot class (not instance). Officialy you can use only variables contained in `$`. That object is containing variables which you gave in initializing code and which was defined inside bot:
 * `$.message`: Discord.Message instance (message with command from Discord server)
 * `$.guildData`: Data of CactuBot contained for specified guild
 * `$.vars`: Empty object - you can save inside that your data
 * `$.evalCmd( "command")`: Method to evaluating commands
 * `$.sendStatus( "message", "ok|warn|error" )`: Send status to Discord channel

Additionally `$.message` has been binded to `m` variable.
You can pass your variables by bot constructor:
```js
// app.js
new CactuDiscordBot( {
  // ...
  evalVars: { myVar:1, mySecondVar:`b` },
} )

// inside command
  console.log( $.myVar ) //-> 1
```

## How to import commands to bot
That's really easy! Type `<prefix>` and bot will return instruction.  
Send `<prefix> $ load commands` and attach the commands file.

You can look at the example usage on [repository homepage](https://github.com/Evolveye/Cactu-discord.js).