# Tutorial for maps.iplabs.ink 

## Introduction

maps.iplabs.ink is an advanced tool designed for generating Splatoon tournament map lists. The main purpose of this platform is to assist organizers in creating varied and high-quality map lists compatible with any tournament style. The creation of a map list on this platform is rather straightforward, involving the following steps:
1. First, decide your map pool, which includes choosing which maps you would and would not like to be included in your list.
2. Next, create the rounds for your map list, this includes deciding the name of the round, the play style (whether it's 'best of' or 'play all') and how many games the round will contain.
3. Lastly, determine which map/mode combinations will be played in each round- Or let the app generate those for you.

### Things to know about the app

* The difference between a map pool and a map list
  * Map Pools provide the selection of maps permitted for each game mode.
  * Map lists consist of a sequence of map/modes that are generally followed in the progression of a tournament.
* Counterpicks: In a tournament setting, these are typically games where a team, following a loss, can choose the map and mode in an attempt to gain an advantage. In the context of this application, counterpicks serve a specific function - they fill in the gap when no map or mode has been previously determined. This means that if a game has neither a specified map nor mode, it is automatically considered a counterpick game in the application.

# Creating a map pool

On the left side of the application, you can find all the options to set up your map pool.

![image](https://github.com/IPLSplatoon/maps.iplabs.ink/assets/47342931/b153954e-c913-4b30-9076-0e84f7f828d4)

To choose maps for your pool, select the game mode you want to include maps for. You will then see a new screen filled with checkboxes representing different maps. By ticking these boxes, you include those maps in the respective mode's pool.

![image](https://github.com/IPLSplatoon/maps.iplabs.ink/assets/47342931/17c2d40e-b35d-43c1-a027-e247c35d08c4)

Continue this process until you've included all the maps you want in your map pool.

# Creating a map list

To begin building a map list, you need to add a new round first.

![image](https://github.com/IPLSplatoon/maps.iplabs.ink/assets/47342931/14d61cd2-6ded-4940-8710-08bc430f9e13)

![image](https://github.com/IPLSplatoon/maps.iplabs.ink/assets/47342931/5556e83b-4b11-4f5b-9121-f0290541e014)

When you add a new round, you're automatically taken to the round's _edit mode_. In this mode, you can modify the round's name, define the play style as either 'best of' or 'play all', and decide the number of games in that round. You can also adjust the round's order in the map list or remove it completely.

![image](https://github.com/IPLSplatoon/maps.iplabs.ink/assets/47342931/72e0b48a-fd4d-4d51-8ab5-61fa30b3b813)

Once you've saved your settings, you will then be directed to the standard round view. Here, you have the option to specify which map and mode combinations should be included in your map list. To do this, simply click on the text of the mode (or counterpick if there is no mode) you wish to modify. This will allow you to select a map from those available in the map pool of that mode.

# Map list tools

![image](https://github.com/IPLSplatoon/maps.iplabs.ink/assets/47342931/37030410-9883-4a8e-8f75-5d0bfdfe1380)

## Generate

The 'Generate' feature enables you to systematically insert map/mode combinations from your pool into your scheduled rounds. With this tool, you can specify whether the generator should replace all games, only switch out counterpicks, or only change non-counterpicks. You also have the option to designate which modes the generator can use. Additionally, you can configure specific settings for each round. For instance, the "do not modify" option will prevent the generator from altering that round, while the "counterpick" choice will generate the first game and populate the remaining games with counterpicks.

## Stats

The 'Stats' function provides you with a visual representation of the frequency of each map's appearance in respective modes. You have the flexibility to choose which rounds the statistics will draw data from.

## Reset

Reset will remove all rounds from the map list. The map pool will be unaffected by this.

# Export map list

![image](https://github.com/IPLSplatoon/maps.iplabs.ink/assets/47342931/28f01aef-9af9-47f6-a520-8d600ab2ef09)

## Share link to view

By pressing the 'Share link to view' button, your map list is opened in a "viewer" page. This page displays a simplified view of your map pool and map list, making it an ideal option for sharing due to its easy navigation. Anyone who has access to the viewer link can also access the editor, where they can create and customize their own versions of the map pool and map list.

## Discord Message

Clicking on this option will format your map list for a Discord message. You can effortlessly copy this formatted text and share it directly in a Discord chat.

## IPL Overlay JSON

If the streamer for your tournament uses [IPL Overlay Controls](https://github.com/inkfarer/ipl-overlay-controls), clicking this feature will generate a downloadable file. The streamer can import this file directly into IPL Overlay Controls, enabling them to integrate round data into the live stream.

# Map pool graphic

Beneath the map pool selectors in the editor, you will find an option to create a "Map Pool Graphic". 

![image](https://github.com/IPLSplatoon/maps.iplabs.ink/assets/47342931/f19eabb8-637f-4a0d-b89a-2f9af0f14c1f)

On this page, you have the power to design a visually appealing map pool graphic to share with tournament participants. It provides you with options to modify certain color elements and the sequence of maps featured in the graphic. Once you've finalized your design, simply click "Save As Image" to download a high-resolution image of your customized map pool graphic.