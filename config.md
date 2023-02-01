Open config in terminal: `node git-clone-and-execute.js config`

`{`
    <br>`"GithubRepo" : "READ THE DOCS https://github.com/etahn-git/git-clone-and-execute/wiki", `
    <br>`"StartCommand" : "READ THE DOCS https://github.com/etahn-git/git-clone-and-execute/wiki", `
    <br>`"CommandsToRunBeforeStartCommand" : "", `
    <br>`"CommandsToRunAfterStartCommand" : "" `
 <br> `} `


GithubRepo = put the github repository url <br>
StartCommand = the command to start the program example "node index.js" <br>
CommandsToRunBeforeStartCommand = these commands will run before the start command (separate the commands with "&&" ex: "dir && ls") <br>
CommandsToRunAfterStartCommand = these commands will run after the start command (separate the commands with "&&" ex: "dir && ls") <br>