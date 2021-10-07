# Download
First, please go to the poggit page and get the latest version.
* Follow this link: https://poggit.pmmp.io/p/FactionMaster 
* Click on the 'Direct Download' button

Go to the plugins folder and put the previously downloaded file there

# Installing and configuration
## General settings
* Restart your server with the stop command
* Go to your plugin_data folder, newt in the FactionMaster
* Open the config.yml file with a text editor
* In it, you will be able to configure most things, the only line that should not be changed is the first

## Database installation
* Put the right information in the config.yml file
* Make sure you only have **SQLITE** or **MYSQL** in the PROVIDER field

## Translation settings
* Open the translation.yml file
* The ``default-translation`` line will be the default language of the command/language description for a new
  * *Please fill in the indexes indicated on the following lines, exemple: FR / EN / SPA*
* **The rest of the lines do not normally need to be changed**

## Faction level settings
* Open the level.yml file
* The only part to be modified will be after ``levels:``
* To add a faction level, please follow this pattern
```
  - type: #reward type (in the next table) 
    value: #value
    cost:
      #if level up is free, put nothing here
      #To have more than 1 cost item, copy paste : 
      - type: #reward type considered for a costing 
        value: #value
```
* The awards available by default through FactionMaster are :

| Award name | Type | Description |
| ---------- | :--: | ----------- |
| Ally limit | allyLimit | Changes the maximum alliance limit for a faction |
| Claim limit | claimLimit | Changes the maximum claim limit for a faction |
| Home limit | homeLimit | Changes the maximum home limit for a faction |
| Member limit | memberLimit | Changes the maximum member limit for a faction |
| Power | power | Gives a specified amount of power |
