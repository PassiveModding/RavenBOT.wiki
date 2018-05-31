Ensure the Database is setup and running before starting the bot

Run BuildWindows.bat if you are on windows to generate a standalone .exe in the release folder, then run that.
Or you can open the Solution in visual studio and start debugging (F5 or click the start button)
<p align="center">
   <img src="http://discord.passivenation.com/2018-06-01_09-30-47.png" width="1024" />
</p>

Go through the setup process.
<p align="center">
   <img src="http://discord.passivenation.com/dotnet_2018-06-01_09-34-02.png" width="1024" />
</p>

To get your discord token, go to https://discordapp.com/developers/applications/me
Either create a new app or use an existing one for a token. If you are creating a new app, enter a name and click Create App,
<p align="center">
   <img src="http://discord.passivenation.com/chrome_2018-06-01_09-35-46.png" width="1024" />
</p>
Next Create a bot user from that app
<p align="center">
   <img src="http://discord.passivenation.com/chrome_2018-06-01_09-37-09.png" width="1024" />
</p>
Click to Reveal the token and then copy it and paste it into the console, make sure to also take note of the client ID as we will need this to invite the bot later on

<p align="center">
   <img src="http://discord.passivenation.com/chrome_2018-06-01_09-37-09.png" width="1024" />
</p>
Enter the token and then set if you would like to auto-run from now on
<p align="center">
   <img src="http://discord.passivenation.com/dotnet_2018-06-01_09-40-07.png" width="1024" />
</p>

The bot will now connect and ensure that the database is initialised. All should be working from there. Just ensure to invite your bot to your server using the following link:
https://discordapp.com/oauth2/authorize?client_id=[YOUR CLIENT ID HERE]