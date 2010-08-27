[[images/Cycles_normal.png]]

## About

The Cycles Demo is a 3D version of the classic [Light Cycles](http://en.wikipedia.org/wiki/Light_Cycles) game from the movie [Tron](http://en.wikipedia.org/wiki/Tron_(film)). The objective is to cause the other cycles to crash into a jet wall that is continuously created as the cycles travel around the arena. The last cycle alive wins the game.

## Getting the Demo

The demo maybe down loaded from the "downloads":http://github.com/dmzdev/cycles/downloads section of the [Cycles Project](http://github.com/dmzdev/cycles) page. Both Mac OS X and Windows versions are available. The Mac OS X version will on run on Intel based Macs with Leopard 10.5 or greater. The Windows version should run on XP, Vista, and Windows 7.

## Installing the Demo for Windows.

Launch the installer executable and follow the on screen instructions.

## Installing the Demo for Mac OS X

Mount the disk image by doubled clicking. Once the disk images has mounted, the cycles.app may be drag to your Applications folder or any where you wish to run it from.

## Running the Demo

[[images/Cycles-Icon2_normal.png]]<br/>
_Application Icon_

Double click the cycles application icon to begin.

## Launch Control Panel

[[images/CyclesGui100b1_normal.png]]<br/>
_Launch Control Panel_

The application opens with a control panel that allows the game to be configured before starting.

### A - Cycle Color

[[images/CyclesGuiColor_normal.png]]<br/>
_Cycle Color Selector_

This drop down menu allows the player to select the color of their cycle. The current choices are Red, Orange, Yellow, Blue, and Spectator. The Spectator is a special mode that allows the player to watch a multiplayer cycle match with out having to participate.

### B - Screen Settings

[[images/CyclesGuiResolution100b1_normal.png]]<br/>
_Screen Resolution Selector_

The Screen Settings area allows the player to configure the game window. The size of the window as well which monitor the window uses may be configured. The Screen Resolution drop down menu allows the player to choose the size of the game window. Full Screen is the default size. This mode will fill the whole screen. The other modes will create windows with the indicated resolution. The Screen field allows the player to choose which monitor the game window will use. Unless the player has multiple monitors, the Screen setting should be left at zero. The AA field allows the play to set the number of antialiasing samples to use. Some older hardware does not support antialiasing. A good number to start with is four samples.

### C - Multiplayer

[[images/CyclesGuiMultiplayer_normal.png]]<br/>
_Multiplayer Checkbox_

The selecting the Multiplayer checkbox allows the player to enable a multiplayer mode. The Multiplayer mode currently works over the player's Local Area Network (LAN).

### D - Multiplayer Settings

[[images/CyclesGuiMultiplayerSettings_normal.png]]<br/>
_Multiplayer Settings_

The Multiplayer Settings pane has three controls for configuring multiplayer game play. Checking the Multiplayer checkbox enables this pane.

The Enable MCP check box should only be check by one player in the multiplayer game. The MCP or "Master Control Program":http://en.wikipedia.org/wiki/Master_Control_Program_(Tron)#Master_Control_Program acts as the game server and provides the synchronization of events for the various players in the multiplayer game. If more than one player has enabled the MCP, the game will not work.

The Drone Cycles field allows the player to add computer controlled cycles to the multiplayer game. The game currently only allows a maximum of six cycles per game. If the total number of players and drone cycles is greater than six, not everyone will be permitted to participate.

The Port field allows the player to change the UDP port used to transmit game state to the other player. Every player must use the same port number in order to play together.

### E -Help

The Help button will launch this page in your default browser.

### F - Cancel

The Cancel button will close the Launch Control Panel without starting the game.

### G - OK

The OK button will start the game with the the setting the player selected in the Launch Control Panel.

## How To Play

The objective is to be the last cycle alive. Crashing into anything will cause a cycle to explode. As soon as a game ends, a new one will begin. The control keys are as follows:

### The controls

* '?' Key - In game help
* Left Arrow - Turn left
* Right Arrow - Turn right
* Up Arrow - Accelerate
* Down Arrow - Decelerate
* 'a' Key - Look right
* 's' Key - Look back
* 'd' Key - Look left
* ',' or 'comma' Key - Toggle dashboard
* '.' or 'period' Key - Toggle dashboard display mode
* shift + 'L' Key - Open Lua Consol
* esc Key - Quit
* command + q Key - Quit (Mac OS)

### The Dashboard

Game information is displayed in the dashboard found in the upper right corner. The dash board has four display mode. The four colored "lights" under the digit display indicates the current mode. Use the "comma" key to toggle between the various modes.

[[images/CyclesModeSpeed_normal.png]]<br/>
_Cycle Speed Mode_

The `Cycle Speed Mode` indicates the cycle's current speed in kilometers per second. The mode light is the first and is green when active.

[[images/CyclesModeWins_normal.png]]<br/>
_Wins Mode_

The `Wins Mode` indicates the number of games won. The mode light is the second and is blue when active.

[[images/CyclesModeKills_normal.png]]<br/>
_Kills Mode_

The `Kills Mode` indicates the number of cycle kills that are a direct result of the player. The mode light is the third and is orange when active. 

[[images/CyclesModeDeaths_normal.png]]<br/>
_Deaths Mode_

The `Deaths Mode` indicates the number of times the player has died. The mode light is the fourth and is red when active.

### In Game Help

Pressing the `?` key will toggle the in game help screen.

[[images/CyclesHelpOverlay100b1_normal.png]]<br/>
