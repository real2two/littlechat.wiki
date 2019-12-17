> **[!] This page is outdated!** Please contribute changes to make our documentation better.

## Configuring Minichat
Currently, all of Minichat's configuration happens in the `settings.txt` file. This file is required for the program to operate, and follows a strict syntax.

#### Host Configuration
Want to change the host server your messages are sent to? You can do this by changing the first 2 lines to the port and IP of the host server:
```
7319 // default port is 7319
minichat.n4t.co // hostname or ip, both work
```
Make sure you don't include the notes, identified by the `//`. The IP that you set must be running the chat host on the port you set, or else you will be unable to connect.

#### Logging Configuration
If you want to log all messages on the host server (even other users!), set the 5th line of the configuration file to `true`. If you don't want to log messages, simply set it to `false` instead. Example below:
```
false // chat messages won't be logged
```
> Messages are only logged as long as you are online.

![](https://i.imgur.com/veptcf7.png)

### Change background image
By default, there is no background image applied. To change this, simply paste the **direct image link** to your specified image on the 3rd line. Simply leave this line blank if you don't wish to add a background image.
```
https://i.postimg.cc/0ynp2tZQ/photo-1574428512652-01ca1eb6f1ed-ixlib-rb-1-2.jpg // uses this image for background
```
You can upload images to a site like [PostImage](https://postimages.org/).

### Change text color
You can change the color of the text in the client by editing the 4th line. Simply replace the default color `FFFFFF` with the color you wish to use. This field only supports hex colors. Be sure not to put any characters in front of or after the color, like `#` or `-`.
```
FFFFFF // hex color without '#'
```
![](https://i.imgur.com/9poWnnC.png)