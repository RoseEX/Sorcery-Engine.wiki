# Starting with databases

When you download a release, a database will already be made for you in the Server/resources folder, in v0.0.153, this database contains an account made to be Admin, let's work on deleting it!

First, download [DB Browser for SQLite](https://sqlitebrowser.org/dl/), install it, and open it.

## Player Database

Drag 'playerdata.db' into the DB Browser window, you will be granted with something like this:

<img width="1919" height="1006" alt="image" src="https://github.com/user-attachments/assets/6b5624a0-ed7c-470a-8abc-9187c3f565aa" />

We don't wanna touch indexes, lets just focus on tables.

Click on the little 'Browse Data' button on top.

<img width="336" height="73" alt="image" src="https://github.com/user-attachments/assets/1a0f6b7d-9c33-4f88-b9f6-dfd83dd5a6df" />

On the 'Table:' dropdown, select Players.

You will see an entry for Rosey:

<img width="708" height="173" alt="image" src="https://github.com/user-attachments/assets/8b86697c-a348-4413-ae13-e6bfb711c73b" />

Click on Rosey, and click the icon with the red arrow to the right:

<img width="282" height="137" alt="image" src="https://github.com/user-attachments/assets/250d189c-f0b9-495f-84b4-da7a34ce0036" />

Next, in the 'Table:' dropdown, go to Users, and do the same with the following table:

<img width="572" height="128" alt="image" src="https://github.com/user-attachments/assets/6c464de4-aff3-4799-b723-09e73229b117" />

I made my email when i was 9 years old, don't blame me. (Also dont worry about my security, that email has been public for ages.)

Once you've deleted those, you're done! 

Hop into the client and make your account!

If you don't get Admin perms by default, hop into DB Browser, Browse Data, Users, find you, use the bottom scrolling bar to reach the Power section, click on it, and add this:
```{"Editor":true,"Ban":true,"Kick":true,"Mute":true,"Api":false}```

<img width="960" height="286" alt="image" src="https://github.com/user-attachments/assets/af5b966e-1538-4978-b7fa-826a32437d4d" />



