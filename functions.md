# VirgoScript Generator
## Functions

In this section we will see how to generate VirgoScript code with the VirgoScript Generator

### Simple Command
Send a simple text:<br>
```php
command(<name>, <description>, <response>, <permissions>, <error>);

// Now let's fill in all the data
command("test", "test", "lol", "0", "You can't do this!");
```
<br>

### Clear Command
Clear messages:<br>
```php
kamikaze(<name>, <description>, <response>, <permissions>, <success-response>, <error>);

// Now let's fill in all the data

kamikaze("clear" "clear messages in the channel", "", "1", "Done!", "No lol");
```

### Embed Command
Send a embed message:<br>
```php
embed(<name>, <description>, <response>, <color>, <permissions>, <error>);

// Now let's fill in all the data

embed("embed", "send a embed message",  "Hy my name is \nFederico but i don't have programmed Virgo but i know PHP very well", "1", "No lol");
```
<br>

### Image Command
```php
image(<name>, <description>, <response>, <imageURL>, <permissions>, <error>);

// Now let's fill in all the data

image("image", "send the Virgo Logo", "This is the Virgo Logo!", "https://virgo.uncoded.xyz/images/logo-light.png", "0", "No lol");
```

## Warnings and Info
### Info
This loader supports the current version (0.5) of Virgo Discord Bot Engine<br>
We will add more features for VirgoScript<br>
This program is <b>supported by the Virgo Discord Bot Engine</b><br>
### Warnings
For the generator to work, all fields must be filled. In case you want to leave an empty field you have to put `" ",`<br>
Please do not insert the `` '' character in the messages as the Generator may break<br>