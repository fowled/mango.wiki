## Table of contents
- [Prerequesites](#prerequesites)
- [Installation](#installation)
- [Structure](#structure)
- [Report a bug](#report-a-bug)

## Prerequesites
* Have a recent **Node.JS** version installed on your machine.
* Having created a Discord application.
* Know where your bot's token is.
* Create a Genius [API key](https://genius.com/api-clients).

## Installation
1. Start by cloning the repo - ```git clone https://github.com/mazzlabs/discord.ts.git```
2. ```cd``` into the created folder and install dependencies - ```npm install```
3. Add your bot token and your Genius API into the ```.env``` file
4. Compile your code - ```npm install -g typescript && tsc```

## Structure
Mango's code is in the ```src/``` folder, divided into subfolders that are pretty self-explanatory.
- [```commands/```](https://github.com/mazzlabs/mango/tree/master/src/commands) → Folder containing all the commands
    - [```fun/```](https://github.com/mazzlabs/mango/tree/master/src/commands/fun) → Folder containing fun commands
    - [```game/```](https://github.com/mazzlabs/mango/tree/master/src/commands/game) → Folder containing game commands
    - [```info/```](https://github.com/mazzlabs/mango/tree/master/src/commands/info) → Folder containing info commands
    - [```moderation/```](https://github.com/mazzlabs/mango/tree/master/src/commands/moderation) → Folder containing moderation commands
    - [```music/```](https://github.com/mazzlabs/mango/tree/master/src/commands/music) → Folder containing music commands
- [```events/```](https://github.com/mazzlabs/mango/tree/master/src/events) → Folder containing events
- [```utils/```](https://github.com/mazzlabs/mango/tree/master/src/utils) → Folder containing various util files

## Report a bug
You can report an issue [here](https://github.com/mazzlabs/discord.ts-template/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc). <br>
You may also create a pull request [at this link](https://github.com/mazzlabs/discord.ts-template/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc).