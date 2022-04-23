This page details the current commands provided with thread-watcher. All commands are so-called slash commands. Some commands take parameters which can be optional or required. Optional parameters will be marked as [*parameter*] and required parameters will be marked as \<*parameter*\>

## Public commands

### /watch [thread]
will toggle the watch status of the provided thread. If no thread parameter is passed the thread in which the command was called will be used. 

### /batch \<action\> \<parent\> [pattern]
\<Action\> describes what will happen to selected threads. It can either be `watch` or `un-watch`.

\<Parent\> is the channel or category of which threads will be targeted

[Pattern] is an optional filter for targeting threads. `*` can be used for a wildcard and `!` at the beginning of the pattern will reverse the filter. 

`/batch watch #channel cool-*` will watch all threads in the channel, #channel, whose names start with `cool-`. Threads that would be watched: `cool-stuff`, `cool-sweden`, and `cool-cool-cool-stuff`. Threads that would **not** be watched: `pancake`, `coolstuff`, and `gaming-moment`

`/batch watch #channel !cool-*` will watch all threads in the channel, #channel, whose names do not start with `cool-`. Threads that would be watched: `pancake`, `coolstuff`, and `gaming-moment`. Threads that would **not** be watched: `cool-stuff`, `cool-sweden`, and `cool-cool-cool-stuff`

### /auto [channel]
will automatically add new threads created in the specified channel to the watchlist. If no channel parameter is passed the channel in which the command was called will be used. 

### /threads
will list all the threads that the bot is watching. Will only list threads which you can see

## Private commands
_added to the server specified in the [config](https://github.com/ffamilyfriendly/Thread-Watcher/blob/main/_config.js) file, property devServer_

### /eval \<code\> [public]
will run the javascript code provided with the \<code\> parameter. If [public] is set to true the result will be viewable by anyone who can see the channel that the command was used in. If public is not set or is false the response will be ephemeral which means only the issuer of the command can see it

```diff
!  Eval can only be used by users in the `owners` array. 
Do not let anyone you don't 100% trust use eval as it will allow them to run code directly on your host
```

### /reload
will reload all the commands

can only be used by users in the `owners` array

(this will be worked on at a later date. Too tired rn)