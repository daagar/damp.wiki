

## Install
Download all of the files by whatever means is desired, and place them in a place of your choosing. Connect
to Aardwolf, and navigate to Toolbox->Module Manager, and 'Install' daagmap_aard.xml. 

From Toolbox->Script Editor, navigate to Scripts->daag_aard->damp->config and change the path in the 'script_path'
line to the path where you have the files downloaded and save the file. 

## Prepare Mudlet
If you haven't already, ensure that you've enabled GMCP support in Settings->General->Enable GMCP.


## Getting started
Everything fires up automatically upon connecting to the MUD. Begin walking around, and the mapper should follow along, creating rooms automatically!

**Be sure to run the command 'protocols gmcp rawcolor' while in-game!** This will eventually be turned on automatically for you, but you need to do this or the mapper will have fits. 

### Doors and Custom Exits
Process for mapping doors or other custom exits:
* Open the door and walk through normally to have the room mapped (ie., open north;north)
* Use the '>' alias to map a custom exit (NOTE: Use commas to separate commands, and use long directions (south, not s)):
    \>open south,south
* Repeat to establish the other direction:
    \>open north,north
* For other custom exits, use the specific command necessary:
    \>climb rope
* Optionally, add a graphical indicator to the map that a door is present:
    ]s closed
    ]e locked

