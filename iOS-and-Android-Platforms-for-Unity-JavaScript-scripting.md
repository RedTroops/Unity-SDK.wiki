<p align="center">
<img src="http://redtroops.com/images/logo_large.png" alt="RedTroops" width="150px">
</p>


#RedTroops SDK 2.0 for Unity

####<a name="iaj"></a>iOS and Android Platforms for Unity JavaScript scripting

1) Create a new *C#* script in your *Plugins* folder (Not in your scripts folder) named *RedTroopsSDK* containing the following:

> Required: Create Plugins folder if it did not exist.

```csharp
using UnityEngine;
using System.Collections;

public class RedTroopsSDK : MonoBehaviour {

    [System.Runtime.InteropServices.DllImport("__Internal")]
    extern static public void GetUnityInterstitial();
    [System.Runtime.InteropServices.DllImport("__Internal")]
    extern static public void GetUnityBanner();

    void GetInterstitial()
    {
        Debug.Log ("Requested Interstitial");
        GetUnityInterstitial();
    }

    void GetBanner()
    {
        Debug.Log ("Requested Banner");
        GetUnityBanner();
    }
}
```

2) Add RedTroopsSDK C# script which we have created in step 1 to a GameObject which will trigger the advertisements (e.g. your GameController). This is done by selecting the GameObject, and selecting "Add a new component" -> RedTroops SDK.

> You may add it on multiple GameObjects.

3) Add the following lines to trigger an interstitial ad:

```js

#if UNITY_IPHONE
if (Application.platform == RuntimePlatform.IPhonePlayer) {
    try{
        this.GetComponent("RedTroopsSDK").GetComponent("RedTroopsSDK").SendMessage("GetInterstitial");
    } catch (err){
        Debug.Log("SDK does not exist");
    }
}
#endif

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

4) Add the following lines to trigger a banner ad:

```js

#if UNITY_IPHONE
if (Application.platform == RuntimePlatform.IPhonePlayer) {
    try{
        this.GetComponent("RedTroopsSDK").GetComponent("RedTroopsSDK").SendMessage("GetBanner");
    } catch (err){
        Debug.Log("SDK does not exist");
    }
}
#endif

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

5) Export your project to Android and to iOS projects.

6) Follow [Unity Android SDK](http://github.com/redtroops/android-sdk) and [Unity iOS SDK](https://github.com/RedTroops/IOS-SDK/wiki/Unity:-iOS-SDK-Integration) documentations for implementations in your exported projects.