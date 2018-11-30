# AgentWorlds API

Actions
```node
agentclient.animate('Print')
agentclient.speak('Hello World')
agentclient.pointat(100,50)
agentclient.move(100,50)
agentclient.put(require('agentworlds-plugin')) // https://github.com/lolsuperscratch/agentworlds/wiki/Plugins
```

Events
```node
agentclient.socket.on('r_speak',function(msg,id) { 
   // speak has received from user
})
agentclient.socket.on('r_animate',function(anim,id) { 
   // user has been animated
})
agentclient.socket.on('r_move',function(x,y,id) { 
   // user has been moved
})
agentclient.socket.on('r_pointat',function(x,y,id) { 
   // user is pointing at position
})
```