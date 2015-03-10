<p align="center">
<img src="http://redtroops.com/images/logo_large.png" alt="RedTroops" width="150px">
</p>


#RedTroops SDK 2.0 for Unity

####<a name="iaj"></a>Android Platform for Unity JavaScript scripting
1) Add the following lines in your scripts to trigger an interstitial ad:

```js

#if UNITY_ANDROID
    try{
        var cls_UnityPlayer =  new AndroidJavaClass("com.unity3d.player.UnityPlayer");
        var obj_Activity = cls_UnityPlayer.GetStatic.<AndroidJavaObject>("currentActivity");
        obj_Activity.CallStatic("showInterstitialAd");
    } catch (err){
        Debug.Log("SDK does not exist");
    }
#endif

```

2) Add the following lines to trigger a banner ad:

```js

#if UNITY_ANDROID
    try{
        var cls_UnityPlayer =  new AndroidJavaClass("com.unity3d.player.UnityPlayer");
        var obj_Activity = cls_UnityPlayer.GetStatic.<AndroidJavaObject>("currentActivity");
        obj_Activity.CallStatic("showBannerAd");
    } catch (err){
        Debug.Log("SDK does not exist");
    }
#endif

```

3) Export your project to Android project.

4) Follow [Unity Android SDK](http://github.com/redtroops/android-sdk) documentation for implementation in your exported project.