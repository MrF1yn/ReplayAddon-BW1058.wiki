# Welcome to the ReplayAddon-BW1058 wiki!

## What does Replay-Addon do?
It is an addon for BedWars1058 which gives users the ability to view there previous games through a simple gui.  
The user interface is very similar to hypixel's replay system.

## How to setup?
1. Download the latest version of ReplayAddon plugin from the github releases.  
2. Download the custom fork of AdvancedReplay called AdvancedReplay-Extended from this github repo releases.  

**Now the setup will differ depending on your server.**  
### Follow this if your Bedwars1058 is running in **SHARED/MULTIARENA** mode:-
1. **Stop your server!**  
2. Put both the ReplayAddon and AdvancedReplay plugin jars in the plugin folder of your server.  
3. Start your server and wait till it fully starts. You will notice that ReplayAddon will automatically stop your server the first time config is generated. **Delete the ``plugins/AdvancedReplay`` folder if you were using the original AdvancedReplay plugin.** 
4. Go to ``plugins/ReplayAddon-BW1058`` and open ``config.yml``
![image](https://user-images.githubusercontent.com/86141373/194368532-90dae3c8-f85b-4788-815d-a7f973db5d57.png)  
5. Set ``server-mode`` to ``shared``.  
6. Next goto ``plugins/ReplayAddon-BW1058`` and open ``database.yml`` and then simply put your database credentials(if you have any). Otherwise its gonna use Local SQLITE by default.
7. Now goto ``plugins/AdvancedReplay`` and open ``config.yml``
![image](https://user-images.githubusercontent.com/86141373/194370144-b466f969-98e3-4eb8-bb86-bdbbfb0a352f.png)  
8. Set ``use_mysql`` and ``upload_worlds`` to ``true``.  
9. Go to ``plugins/AdvancedReplay`` and open ``mysql.yml`` and put you mysql database credentials. **ITS COMPULSORY**.  
10. Now start your server and enjoy the replay feature.





