## Install Node Version Manager 

1. https://github.com/creationix/nvm

2. Add to ~/.bash_profile:
   ```
   export NVM_DIR="/Users/<YOUR_USER>/.nvm"
   [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"  # This loads nvm
   ```

3. First time install with NVM
   ```
   source ~/.nvm/nvm.sh
   nvm install 4.2.2
   nvm alias default 4.2.2
   nvm use 4.2.2
   ```  

   Alternatively install node v0.10.33 from http://nodejs.org/dist/

4. Install git from https://mac.github.com/ (get project and **create .env and agent_conf.json files** ask someone from the team for it)

5. Install Heroku from https://toolbelt.heroku.com/

## Mongo DB
~~1. Download from https://www.mongodb.org/downloads v2.4~~

~~2. To start automatically on MAC startup see here: https://alicoding.com/how-to-start-mongodb-automatically-when-starting-your-mac-os-x/~~

A better way than the one described above, which doesn't requires running mongo as root is using brew.

After installing with ```brew install mongodb``` you can follow the instructions in the installation output. When I installed it was using the following command, but it might change between brew versions:
```
brew services start mongodb
```
this will make mongo run automatically on login.


## Install growl 
    $ sudo gem install terminal-notifier
    $ npm install growl
for details see https://www.npmjs.com/package/growl

## Install redis [no need for now]
1. User Version v2.8, see instructions here: http://jasdeep.ca/2012/05/installing-redis-on-mac-os-x/
or: http://redis.io/topics/quickstart
Basically, download the package and compile.

2. To start automatically on MAC see here: http://naleid.com/blog/2011/03/05/running-redis-as-a-user-daemon-on-osx-with-launchd
change the following values:
'''
   <string>/usr/local/bin/redis-server</string>
   <string>/usr/local/etc/redis.conf</string>
'''
to your own compilation directory.

# Possible errors
* if when running server u get error
Could not load the bindings file from bcrypt library run: 
$ npm rebuild
for details: see https://github.com/pilwon/ultimate-seed/issues/54

## Sync the repositories Locally 
From github, enter the desired repositories (at least do this for noobaa-core, noobaa, noobaa-signaling, noobaa-util) and choose "Clone To Desktop" .It's best to create a directory under you home folder and sync all repositories there.

## Before start
before building with *npm install* a compiler is required. there are 2 options:
* install Xcode from the app store or https://developer.apple.com/downloads/
* install only llvm using home-brew (http://brew.sh): `brew install llvm`

After Xcode\llvm is installed:
```
    cd noobaa-core
    npm install
```
## Create an admin user in db
    Make sure mongod is running, if not, run it now.
    mongo    
    use nbcore    
    db.addUser( { user: "admin", pwd: "admin", roles: [ "readWrite" ] } )  

## Run the Web server
    cd noobaa-core
    npm start

## Setup Client
`node src/client/client_cli.js --setup --address http://127.0.0.1:5001`

## Create Agents
'''node src/agent/agent_cli.js --address http://127.0.0.1:5001   
agent-cli > create_some(5)'''   

## Signaling server
'''cd noobaa-signaling/src/
node signaling_server.js'''
or by default use the one in heroku

## Agent
    cd noobaa-core
    ./node_modules/atom-shell/darwin/Atom.app/Contents/MacOS/Atom src/agent/index.js

## Client cli
     cd noobaa-core
    ./node_modules/atom-shell/darwin/Atom.app/Contents/MacOS/Atom src/client/start.js