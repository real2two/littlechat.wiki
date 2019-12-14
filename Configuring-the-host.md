> #### **Note:**
> This page is not completed and needs to be edited.

### Configuring the host.
There are 2 host files in the folder "host".
`host.exe` (code: `host.bas`) and `discordhost.exe` (code: `discordhost.bas`).

`install.bat` is required to run and `bot.js` (downloads discord.js) would be a required file if you use `discordhost.exe`, which is used for connecting the chat with Discord (read message only). 

For `bot.js`, you need to manually configure `const token = ""` and `const channelid = ""` in the code. The channel id is the channel you want to send messages from the chat program. The token is the Discord bot token.

Running any of the 2 host files will run the host. If you run it straight from the QB64 editor, you will get a console instead of a program, so you can scroll up and down and copy and paste, a feature that isn't currently working in the `.exe` program.

The default port is `7319`, but if you have experience with QB64 and want to change it, it won't break anything so feel free.
Please consider tweaking the code for any proper blacklist/whitelist system if you don't want anyone to be able to access your chat server without permission. This is **not** included by default.
