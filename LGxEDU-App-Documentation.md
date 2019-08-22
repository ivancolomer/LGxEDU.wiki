# Documentation

## Installation

You can now install the App to your tablet from Google Play!
You can find it by searching Liquid Galaxy For Education in your search bar, or just pressing the following link:
[https://play.google.com/store/apps/details?id=com.lglab.ivan.lgxeducontroller](https://play.google.com/store/apps/details?id=com.lglab.ivan.lgxeducontroller)

## Configuration

In order to configure properly the application to make it work with a LiquidGalaxy installation follow this steps:

### LiquidGalaxy settings

1. Go to Administration Tools page (button on the top-right corner of the first screen).
2. Write the Admin Password, the default is 'lg' (without '').
3. Once you are in the Administration Tools page, go to Settings Page (button on the top-right corner).
4. There you will find a bunch of settings. For LiquidGalaxy settings you will have to modify all the settings that start with LiquidGalaxy (such as LiquidGalaxy SSH-USER) with the correct values. Make sure that if you LiquidGalaxy installation is on Chromebooks the setting LiquidGalaxyChromeBook Installation is enabled, if not the navigation tool won't work.

### LiquidGalaxy KML API settings

1. Go to Administration Tools page (button on the top-right corner of the first screen).
2. Write the Admin Password, the default is 'lg' (without '').
3. Once you are in the Administration Tools page, go to Settings Page (button on the top-right corner).
4. There you will find a bunch of settings. For LiquidGalaxy settings you will have to modify all the settings that start with KML-API with the correct values. Make sure that if you LiquidGalaxy installation is on Chromebooks the setting LiquidGalaxyChromeBook Installation is enabled, if not the navigation tool won't work.

## Create new content

In order to create new content you must go to Administration Tools page as mentioned above. Then, click on MANAGE GAMES tab. After that, click on the '+' green button and choose 'Create a new game' option. A new window will appear were you will be able to fill the name of the game, what kind of game (Trivia, Millionaire or GeoFinder), a category (such as Economy, Geography... you can also create new categories by typing one that doesn't already exist) and a image for the game. After that, click on the 'CREATE' button and a new activity will appear. You can add and delete pages by pressing buttons on the right-top corner. Fill the gaps with the information asked. Make sure you don't miss empty any gap, or you won't be able to save the game. 

## Share content

There are multiple ways of sharing content. 

### Sharing content peer-to-peer

If you want to share content to another app you can press the blue button with the share icon on the game in the MANAGE GAMES tab of Administration Tools page. There you will be able to choose how you want to share it (via Bluetooth, via Gmail, ...)

### Sharing content to everyone

If you want to share content to everybody, click the Drive Icon instead, it will upload the content to your drive account and it will add view permission to LiquidGalaxyLAB account. Once the content has been checked by LiquidGalaxy, it will be added to the public folder so everyone will be able to download it and add it to their app. 

### Importing content

If you want to import a file someone has sent you, you should click the green '+' button on the center-bottom of the MANAGE GAMES tab of Administration Tools page. Click on 'import game from your storage' option and then just search for the file.

If you want to import a file from the LiquidGalaxyLAB repository you should follow the same process than before but click on 'Download a game from LiquidGalaxyLAB repository' and a browser will be displayed where you will find some uploaded games to the public shared folder. 

## Use Google Assistant to play games with your voice

In order to use Google Assistant with this project you must install the following library into your master:

[https://github.com/ivancolomer/Google-Assistant-API-for-liquid-Galaxy](https://github.com/ivancolomer/Google-Assistant-API-for-liquid-Galaxy)

Follow the instructions there to install the API and run Ngrok. Once both are running, modify into your DialogFlow project the Fulfillment with the new Ngrok address. 
You will also have to modify index.js from the Google Assistant API and change the const ANDROID_APP to the IP address of the Android device.

## Games

There are 4 different kind of games:

* TRIVIA: a set of question are displayed one by one to the student with it's 4 possible answers. The student has to choose the right one in order to get a point.
* TRIVIA (multiplayer): it's the same game, but instead of playing alone, more players can join and choose different answers. Who will get more points?
* GEOFINDER: you have to find where is the building, country, ... whatever the question asks. In order to get the points the android application gets the exact position (lat, lon) where the student is and will calculate an score based on the distance between the correct location and the current location. Since the place to find can be big places, such as countries, or little ones, such as buildings, a parameter can be set (when creating the question) where you can put the area of the place (in km2).
* MILLIONAIRE: have you ever seen the Who wants to be a millionaire TV show? This kind of game let students choose different answers simultanously by having the option of give points to multiple answers. In the next question, the student will only have the points assigned to the previous correct answer.
