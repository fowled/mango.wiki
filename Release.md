# Installing the release
Want to create your own Mango bot? You're in the right place. Let's begin the tutorial.

## Requirements
- Having [Node.JS installed](https://nodejs.org/en/) on your PC
- Already having created your [Discord bot](https://discordapp.com/developers/applications/)

## Downloading the release
First, download the [latest release](https://github.com/Ma15fo43/Mango/releases). Be sure to choose the `.zip` compressed folder!

## Setting up the bot
Then, unzip the binary you just downloaded. Enter that folder with your CMD/Terminal.

![image](https://user-images.githubusercontent.com/37367577/78472437-0c371880-7739-11ea-8416-2a3a4b84312e.png)

After that, enter the following command: `npm install` and wait for npm to install everything you need. 👌 
<br>Here's the result on my screen.

![image](https://user-images.githubusercontent.com/37367577/78472475-61732a00-7739-11ea-8296-85c1bbd19b99.png)

You now have a `node_modules` folder which contains all the bot's dependencies. Congrats! 🎉 

![image](https://user-images.githubusercontent.com/37367577/78472490-88c9f700-7739-11ea-8033-d12357a98cf7.png)

## Adding the bot's token
For this step, you'll need your the token of your Discord bot. If you don't know how to do that, no worries, here's a [ez pz tutorial](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token) showing you how to do it.
<br>Once you've grabbed this series of letters and numbers, open your favorite text/code editor and edit the `.env` file like this: 

![image](https://user-images.githubusercontent.com/37367577/78472630-ced38a80-773a-11ea-9aa2-568022b0f31d.png)  

_💡 Pro tip: don't try to copy the screen's token, it won't work._ 

Congratulations, your bot is now able to login. But there is one last thing you need to know...

## Compiling code
Because Mango is made with TypeScript, you need to compile the code every time you make a modification.
<br>Simply enter the `tsc` command. 

![image](https://user-images.githubusercontent.com/37367577/78472723-6c2ebe80-773b-11ea-9cef-c28eb685d3b0.png)
 
## Launching the bot
You can launch the bot with the following command: `node .`