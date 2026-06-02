# First, read the Intersect Engine tutorials, setup is essentially the same, i will make a quick summary here just in case!

---

# Setting up the engine

Once you unzip the Sorcery Engine zip file, you will be met with 2 folders, Editor + Client, and Server.

First, go into the Server folder, you will be met with the following files:

<img width="263" height="335" alt="image" src="https://github.com/user-attachments/assets/695a4c30-c702-41e6-bf31-28ba11cadb84" />

Next, go into the resources folder, and open up the config.json.

Essentially, you only want to touch these values for now:

```{
  "GameName": "Intersect",
  "ServerPort": 5400,
  "AdminOnly": false,
  "BlockClientRegistrations": false,
  "MaxClientConnections": 100,
  "MaximumLoggedInUsers": 50,
  "UPnP": true,
  "OpenPortChecker": true,
  "PortCheckerUrl": null,
  "Logging": {
    "ShowSensitiveData": false,
    "Level": "Information",
    "Chat": true,
    "GuildActivity": true,
    "Trade": true,
    "UserActivity": true
  },
```

By default, Intersect uses UPnP, which you can see is enabled, this makes it so it automatically opens up the selected ServerPort, without you having to 
risk going through your router.

The rest of the configs are self explanatory, i suggest you keep every Logging space in true, as if anything goes wrong, you WANT to know what specifically.

If you want to make your game only accesible to admins (trusted people), set AdminOnly to true, and only you and selected people will be able to join, i will show how to add more people to Admin in the future through databases, but currently, you can set them as Admin through an ingame menu that you open with the Insert key, clicking on them, and setting power to Administrator. (Your game needs to have AdminOnly set to false for this, after you set the person in question, you can enable it)

Another way of setting the game as AdminOnly to true (or false), is through the server console, using commands.
Basically, just use the makeprivate command as shown below.

<img width="828" height="57" alt="image" src="https://github.com/user-attachments/assets/c5c98690-f81d-4ee5-9566-4c6d89a79bf7" />

This way, you don't risk players hopping in your game while you edit stuff, and seeing things they shouldn't see until later.

## Editor sync

For your Editor changes to sync, you don't _have_ to close the client entirely, just log out, and once you make your changes, log back in!
(This will NOT work if you've added new assets, for every asset update, you need to close the client, and every client needs to have the same resources.)

## Server commands

Whenever you open the server, just wait for it to finish booting, and then type 'help' into the console, you will be met with a list of commands then.

# Tips, tricks, and ball knowledge

## Updating your game.

When updating your game, you basically have 2 types of updates:
1. Update with existing assets

