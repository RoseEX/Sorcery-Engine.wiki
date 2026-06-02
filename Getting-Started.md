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

Once the server is open (by opening Intersect Server.exe), go into the Client.exe, and make an account, you will use those credentials for the Editor.exe, so don't forget them!

## Editor sync

For your Editor changes to sync, you don't _have_ to close the client entirely, just log out, and once you make your changes, log back in!
(This will NOT work if you've added new assets, for every asset update, you need to close the client, and every client needs to have the same resources.)

## Server commands

Whenever you open the server, just wait for it to finish booting, and then type 'help' into the console, you will be met with a list of commands then.

---

# Tips, tricks, and ball knowledge

## Updating your game.

When updating your game, you basically have 2 types of updates:
* Update with existing assets
* Update with new assets

When making an update with existing assets, just save everything in the editor, and force everyone out of the game (can be done with makeprivate)

When making an update with new assets, the process changes:

First, make a separate folder, this should also be done when distributing your game for the first time, call it something like "Yourgame-Version", and save it.
Then, copy over the following selected files:
<img width="266" height="448" alt="image" src="https://github.com/user-attachments/assets/b006d8cc-9dd2-474c-990c-9a64f797f3a7" />

Make sure that the resources folder has your new assets so you don't have to do this again!

Now, every time you want to update your game with new assets, copy your resources folder from your Editor + Client folder over to the one you made previously, zip it up, and it's ready to go.

## Making Domain Expansions

First, hop into your favorite pixel art program, and make a circle, fill it with the look of your domain (you can do this in another program like photoshop for more detail), and put it into resources/misc inside your Editor + Client folder, it HAS to be a .png file, or else this will not work.

After that, go into the Editor, click on Game Editors, and Domain Expansions, then to create one, click New, you will be met with something like this:
<img width="844" height="507" alt="image" src="https://github.com/user-attachments/assets/e4610e80-4468-468d-855d-696cc6364377" />

Adjust the values of your domain to your liking while following this guide
* Radius: Self explanatory, tile size is already known since you can paint on the map, use that as a reference.
* Duration: In miliseconds, put how much you want your domain expansion to last.
* Cooldown: Same as above, but for how much time needs to pass before your Domain is ready again.
* Domain Power: This will determine the winner in clashes, if met with a Domain of equal power, both will have their effects disabled.
* Traps Entities Inside?: Keep this on yes until further updates.
* Overlay Texture: Here, put the whole file name of the picture you made before for the look of your domain, example: domain1.png
* Locked Spell: Follow the following guide:

Next, go to Game Editors again, and Spells, make a new one, and make it's type DomainExpansion, you will be met with something like this:
<img width="964" height="592" alt="image" src="https://github.com/user-attachments/assets/47d12a77-477e-4870-8925-c454b8b164a2" />

Set the cooldown to the same number as your Domain cooldown for visual representation, set Cast Time (in miliseconds) to how long it should take to cast the domain, for example: 1000 (1 second)

Select it's icon (you have to put the icon png into resources/spells), i suggest to make it Bound, and if you have a sprite casting animation for this Domain, select it in Sprite Cast Anim, the spritesheet for that animation should already be in resources/entities.

Then, in the Domain Expansion tab at the far right, select the Domain you created before.

Lastly, go back into the Domain Expansion editor, select the one you just made, and in LockedSpell, select the one you just made, and voila!

If you wanna add any specific VFX, put your effect spritesheet into resources/animations, and in the Spell tab for your Domain, select it in Extra Cast Anim! (You have to make the actual animation in the Animation Editor, in the same Game Editors tab at the top.)
