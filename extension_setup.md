<a id="top"></a>

# Setup

The Google Play Services setup comprises two parts: 

* [Google Play Setup](#google-play-setup)
* [Extension Setup](#extension-setup)

<br />

## Google Play Setup

Before you can add any cloud sync code and test it, you first have to [set up an app listing](https://support.google.com/googleplay/android-developer/answer/113469?hl=en) on your [Google Play Developer Console](https://developer.android.com/distribute/console/index.html) for the game and you will also have had to upload an APK to one of the available channels for testing - either Internal Test (recommended), Alpha or Beta is fine. Once that has been done, you will also need to set up the **Game Services** for the app.

From the Developer dashboard, click the **Game Services** button on the left, then click the **Add New Game** button:

![](assets/CloudSync_AddServices.png)

This will then show you a screen where you have to give some details about the game, including a name and a category:

![](assets/CloudSync_GameDetails.png)

After filling in the information and pressing **Continue**, you will now need to go to the **Linked Apps** section and get the **App ID** and set the app as being for **Android**:

![](assets/CloudSync_GetID.png)

The **App ID** is shown at the top and you will need to take a note of it as we'll be using it in GameMaker later. When you click the Android button, you will then be prompted to give some information about the app you want to link the services too, and you should link it to an app that you have previously uploaded to the store.

Once that's done, we have one final task and that is to enable Cloud Saving for the game services. This is done from the **Game Details** page:

![](assets/CloudSync_SetSaving.png)

Before publishing the game publicly, you will need to complete the rest of the game details on this page, but for now, you can simply enable saving and then continue on to add the code into your project in GameMaker.

<br />

## Extension Setup

The Google Play Services extension is to be used alongside your Google Developer account ([web page](https://developers.google.com/)). All the required personal leaderboard ids and achievement ids should be managed from there.

> **:warning: IMPORTANT**
>
>  Before using this extension make sure to correctly set up your Android application following the steps on [this article](https://help.yoyogames.com/hc/en-us/articles/360004274212-Google-Play-Services-How-To-Use-This-In-Your-Games). It's also important to note that the demo provided with extension is a reference demo meaning it cannot be played as is, as it would need our `.keystore` and our Google Services ID which cannot be included with the package.
<br>

1. The extension setup will require the user to **double click** the extension asset in the asset browser and fill in the information regarding the GooglePlayServices account. <br>

   ![](assets/gps_setup_ext_options.png)

2. As the Google Developer Console layout might change in the future you can check their official guide on setting up leaderboards: [Adding Leaderboards](https://developers.google.com/games/services/common/concepts/leaderboards#creating_a_leaderboard).

3. As the Google Developer Console layout might change in the future you can check their official guide on setting up achievements: [Adding Achievements](https://developers.google.com/games/services/common/concepts/achievements#creating_an_achievement).


<br><br>

---