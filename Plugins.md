# What is AgentWorlds Plugin?
AgentWorlds Plugin is a new feature that who use plugins for users with npm package.

# use plugin
Search "agentworlds" in [npm](https://npmjs.com) and you will see plugins for agentworlds. like named "agentworlds-plugin" you can use it.

or

[click this link](https://npmjs.com/search?q=agentworlds) (if plugins does not exist will redirected to main npm package)

when you installed a plugin, make sure agentworlds is installed and use this:

```js
  // client is agentworlds client
  client.put(require('agentworlds-plugin'))
```

# make plugin

You have to use this code to make plugin
```js
  module.exports = function (client,verify) {
     // this will verify if it is agentworlds plugin
     if (!verify) {
        // github_url is your github repo
        return {agentworlds:true,github_url:"https://github.com/user/repo"}
     }
     // do anything with your plugin
     // client is agentworlds client
  }
```

then test your plugin:

```js
   client.put(require('./my-agentworlds-plugin.js'))
```

when you done, publish an npm package named "agentworlds-plugin-()" or anything you want. then users will use your plugin and create issue at your github repo if you make a mistake

# Plugin Rules

 1. Dont copy or fork another plugins
 2. Must Follow AgentWorlds Rules
 3. Dont use bad words at your plugin name.
 4. Dont use your username at your plugin name.
 5. Dont use another github repo if that's not you

Breaking Rules will get users not use your plugin or making users trying to use your plugin for breaking rules for fun.


