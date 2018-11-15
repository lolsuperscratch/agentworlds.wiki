# To use AgentWorlds for your website.

Add this Script (Needs Jquery):
```html
   <link rel="stylesheet" type="text/css" href="https://gitcdn.xyz/repo/pi0/clippyjs/master/assets/clippy.css">
   <script src="https://kindhearted-tulip.glitch.me/agentworlds.js"></script>
```

Or Make Sure do not add automatically:
```html
  <link rel="stylesheet" type="text/css" href="https://gitcdn.xyz/repo/pi0/clippyjs/master/assets/clippy.css">
  <script src="https://kindhearted-tulip.glitch.me/agentworlds-noadd.js"></script>
  <script src="https://unpkg.com/jquery@3.2.1"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/socket.io/2.1.1/socket.io.js"></script>
  <script src="https://unpkg.com/clippyjs@latest"></script>
```

# Setting Up Client
Create the file named '/agentclient.js' and use this
```js
   // default agent name is Clippy (Bots is just default as F1) leaving the empty room will default as Website's Href.
   // Make callback with agent but something else will join and you need to do this
   var agentclient = AgentWorlds.start("AGENT_NAME",'YOUR_ROOM') 
   // make the player controller like mouse and keyboard but remember do not act as a bot!
   var texttypes = "";
   var speaktimeout = 10000;
   // TODO: Add input and button for great chatting.
   $('body').keypress(function (e) {
       //speaktimeout = speaktimeout + 30;
       // add key who the user pressed key.
       if (e.key == "Enter") return agentclient.speak(texttypes) // user pressed enter
       if (e.key == "Backspace") { 
        // erase text even if is clippy
       texttypes = "";
       agentclient.animate('Writing'); 
       return;
      }
       texttypes = texttypes + e.key
       agentclient.animate('Writing') // if is clippy
       
   })
   // when user stops typing then speak it automatically (UnComment this if you want to be speaked automatically)
   //setInterval(function (){
   //    speaktimeout = speaktimeout - 30
   //    if (speaktimeout < 0) {
   //       speaktimeout = 10000;
   //       if (texttypes == "") return; // who user don't type will stop
   //       agentclient.speak(texttypes)
   //       texttypes = "";
   //    }
   //},2000)
```
and add this script:
```html
   <script src="/agentclient.js"></script>
```
Done! you can play agentworlds client in your website!<br>
or you gonna need customize to make agent do animations, jokes etc.