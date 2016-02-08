1) copy the cpp file and gyp file to windows  
2) npm install -g node-gyp (requires python and express see [here](https://github.com/TooTallNate/node-gyp))  
3) change your cpp file  
4) run: node-gyp configure build  
5) this creates a build folder in your local directory.   
6) the library is under build-> Release - .node file  
  
the code that shifts between c++ and node uses node addons:  
[Node Addons](https://nodejs.org/api/addons.html)  
[Simple example](http://www.benfarrell.com/2013/01/03/c-and-node-js-an-unholy-combination-but-oh-so-right/)  
  
requires adding special includes to your cpp file:  
`#include <node.h>`  
`#include <v8.h>`  
`using namespace v8;`  
  
  
notice there is not yet a good way to test this code other than manually
to test manually you can run the following:
 
`var myaddon = require("./activeUsers.node");`  
  
`function isEmptyObject(obj) {`  
  `return !Object.keys(obj).length;`  
`}`  
  
`setInterval(function() {`    				
		`var actUsers = myaddon.activeUsers();`  
		`var res = (new Date())+' '+JSON.stringify(actUsers)+' '+(actUsers && !isEmptyObject(actUsers) ? 'There are active users' : 'There are NO active users')+'\r\n';`  
		`console.log(res);`  
    
`}, 15000);`  


this code will run in an endless loop and write its results to the console  
you can then logout or lock the user or just wait for the screen saver to start and after 20   
seconds see that the console has a line that shows that there were no active users  