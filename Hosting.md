So, you want to host your own instance of thread-watcher? You've come to the right place!
## Prerequisites  
* [nodejs](https://nodejs.org/en/) _(18.0.0+ recommended, bot might not function in lower versions)_
* [node package manager](https://www.npmjs.com/) _(should be automatically installed with nodejs)_
* [discord bot token](https://discord.com/developers/applications) _(should be straightforward to get, otherwise google how to)_
* [git](https://git-scm.com/downloads) _(not necessarily required but will be used in this guide)_

## Installing
* set up a empty directory for the bot and enter said directory
* run `git clone https://github.com/ffamilyfriendly/Thread-Watcher.git .`. This will download the code into the directory
* run `npm i`. This will download all required packages listed in the `package.json`
* open `_config.ts`, you will need to enter the bot token you got earlier and you might want to change the owners' array to include your id. The config file is documented and will help you with this process
* rename `_config.ts` to `config.ts`
* run `npm run build` to compile the [typescript](https://www.typescriptlang.org/) code to JavaScript 

## Running 
* run `npm run start`
* (alternatively you might want to use something like [pm2](https://pm2.keymetrics.io/) to ensure the bot is always running in the event of a crash

Congratulations! Thread watcher should now be ready to use 😎 If you have any troubles or other inquiries about the bot you can find a link to the support server below