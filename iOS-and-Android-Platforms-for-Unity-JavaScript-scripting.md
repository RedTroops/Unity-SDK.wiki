<p align="center">
<img src="http://redtroops.com/images/logo_large.png" alt="RedTroops" width="150px">
</p>


#RedTroops SDK 3.2 for Unity

####<a name="iaj"></a>iOS and Android Platforms for Unity JavaScript scripting

1) Create a new *C#* script in your *Plugins* folder (Not in your scripts folder) named *RedTroopsSDK* containing the following:

[Download link](https://raw.githubusercontent.com/RedTroops/Unity-SDK/master/RedTroopsSDK.cs)

Or copy and paste into `Plugins/RedTroopsSDK.cs`:

> Required: Create Plugins folder if it did not exist.

```csharp
using UnityEngine;
using System.Collections;

public class RedTroopsSDK : MonoBehaviour {

    [System.Runtime.InteropServices.DllImport("__Internal")]
    extern static public void getAd(int adType);
    [System.Runtime.InteropServices.DllImport("__Internal")]
    extern static public int checkAd(int adType);

    public void GetInterstitial()
    {
        Debug.Log ("Requested Interstitial");
        getAd(2);
    }

    public void GetTopBanner()
    {
        Debug.Log ("Requested Top Banner");
        getAd(0);
    }

    public void GetBottomBanner()
    {
        Debug.Log ("Requested Bottom Banner");
        getAd(1);
    }

    public void GetNative()
    {
        Debug.Log ("Requested Native");
        getAd(3);
    }

    public void GetAudio()
    {
        Debug.Log ("Requested Audio");
        getAd(4);
    }

    public void GetVideo()
    {
        Debug.Log ("Requested Video");
        getAd(5);
    }

    public bool CheckInterstitial()
    {
        Debug.Log ("Checking Interstitial");
        return checkAd(2) == 1;
    }

    public bool CheckTopBanner()
    {
        Debug.Log ("Checking Top Banner");
        return checkAd(0) == 1;
    }

    public bool CheckBottomBanner()
    {
        Debug.Log ("Checking Bottom Banner");
        return checkAd(1) == 1;
    }

    public bool CheckNative()
    {
        Debug.Log ("Checking Native");
        return checkAd(3) == 1;
    }

    public bool CheckAudio()
    {
        Debug.Log ("Checking Audio");
        return checkAd(4) == 1;
    }

    public bool CheckVideo()
    {
        Debug.Log ("Checking Video");
        return checkAd(5) == 1;
    }
}
```

2) Add RedTroopsSDK C# script which we have created in step 1 to a GameObject which will trigger the advertisements (e.g. your GameController). This is done by selecting the GameObject, and selecting "Add a new component" -> RedTroops SDK.

> You may add it on multiple GameObjects.

3) Add the following lines to trigger all or any of the ads:

```js

#if UNITY_IPHONE
if (Application.platform == RuntimePlatform.IPhonePlayer) {
    try{
        this.GetComponent(RedTroopsSDK).GetInterstitial();
        this.GetComponent(RedTroopsSDK).GetTopBanner();
        this.GetComponent(RedTroopsSDK).GetBottomBanner();
        this.GetComponent(RedTroopsSDK).GetNative();
        this.GetComponent(RedTroopsSDK).GetAudio();
        this.GetComponent(RedTroopsSDK).GetVideo();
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
        obj_Activity.CallStatic("showBannerAd");
    } catch (err){
        Debug.Log("SDK does not exist");
    }
#endif

```

4) Add the following lines to check if an advertisement is ready to be shown:

```js

#if UNITY_IPHONE
if (Application.platform == RuntimePlatform.IPhonePlayer) {
    try{
   			if(this.GetComponent(RedTroopsSDK).checkInterstitial()){
                  // Do Something
            }
            if(this.GetComponent(RedTroopsSDK).checkTopBanner()){
                  // Do Something
            }
            if(this.GetComponent(RedTroopsSDK).checkBottomBanner()){
                  // Do Something
            }
            if(this.GetComponent(RedTroopsSDK).checkNative()){
                  // Do Something
            }
            if(this.GetComponent(RedTroopsSDK).checkAudio()){
                  // Do Something
            }
            if(this.GetComponent(RedTroopsSDK).checkVideo()){
                  // Do Something
            }
        } catch (Exception err){
            Debug.Log("SDK does not exist");
        }
    }
#endif
```

> Note: Currently checking if an ad is loaded is only available for iOS projects.

5) Export your project to Android and to iOS projects.

6) Follow [Unity Android SDK](http://github.com/redtroops/android-sdk) and [Unity iOS SDK](https://github.com/RedTroops/IOS-SDK/wiki/Unity:-iOS-SDK-Integration) documentations for implementations in your exported projects.