# make server
The Server Launcher is located at [NPM Package](https://www.npmjs.com/package/agentworlds-server) or [Github](https://github.com/lolsuperscratch/agentworlds-server)

Now what you need to do.
Install NPM Package and see [readme](https://github.com/lolsuperscratch/agentworlds-server#usage) for usage

if you did make server then go to /server.html?SERVER_HREF at agentworlds website or you open localhost then it will be redirected.

when you done making server, create issue to show off your server! users will join your server. :smiley: 
# join server

For Joining Server, see issue to search servers that you can join or you make a bot to join this server.

This what it looks like:
![server page](https://i.imgur.com/08W7gGw.png)
<br>
You see agents in this server if you join this server.

# agentworlds client for servers

## node.js
Use this code to join this server at:
```js
   var agentclient = AgentWorlds.server.start('AGENT_NAME','lobby','SERVER')
```
## website
Use this script in _index.html_:
```html
   <script src="https://kindhearted-tulip.glitch.me/agentworlds-server-client.js"></script>
```
and use this code in _agentclient.js_:
```js
   var agentclient = AgentWorlds.start('AGENT_NAME','lobby','SERVER')
```

# draw.io
![](https://i.imgur.com/siGtv3M.png)

