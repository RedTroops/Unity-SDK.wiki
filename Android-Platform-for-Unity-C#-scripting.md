<p align="center">
<img src="http://redtroops.com/images/logo_large.png" alt="RedTroops" width="150px">
</p>


#RedTroops SDK 2.0 for Unity

####<a name="ac"></a>Android Platform for Unity C# scripting
1) Add the following lines in your scripts to trigger an interstitial ad:

> You need to import System to enable error catching. Add `using System;` to the top of your script.

```csharp

#if UNITY_ANDROID
    try{
        using (AndroidJavaClass cls_UnityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer")){
            using (AndroidJavaObject obj_Activity = cls_UnityPlayer.GetStatic<AndroidJavaObject>("currentActivity")){
                obj_Activity.CallStatic("showInterstitialAd");
            }
        }
    } catch (Exception err){
        Debug.Log("SDK does not exist");
    }
#endif

```

2) Add the following lines in your scripts to trigger a banner ad:

```csharp

#if UNITY_ANDROID
    try{
        using (AndroidJavaClass cls_UnityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer")){
            using (AndroidJavaObject obj_Activity = cls_UnityPlayer.GetStatic<AndroidJavaObject>("currentActivity")){
                obj_Activity.CallStatic("showBannerAd");
            }
        }
    } catch (Exception err){
        Debug.Log("SDK does not exist");
    }
#endif

```

3) Export your project to Android project.

4) Follow [Unity Android SDK](http://github.com/redtroops/android-sdk) documentation for implementation in your exported project.
