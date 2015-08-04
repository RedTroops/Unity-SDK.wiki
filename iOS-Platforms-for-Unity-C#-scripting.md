<p align="center">
<img src="http://redtroops.com/images/logo_large.png" alt="RedTroops" width="150px">
</p>


#RedTroops SDK 3.2.0 for Unity

####<a name="ic"></a>iOS Platforms for Unity C# scripting

1) Create a new *C#* script in your scripts folder named *RedTroopsSDK* containing the following:

```csharp
using UnityEngine;
using System.Collections;

public class RedTroopsSDK : MonoBehaviour {

    [System.Runtime.InteropServices.DllImport("__Internal")]
    extern static public void getAd(int adType);
    [System.Runtime.InteropServices.DllImport("__Internal")]
    extern static public int checkAd(int adType);

    public static void GetInterstitial()
    {
        Debug.Log ("Requested Interstitial");
        getAd(2);
    }

    public static void GetTopBanner()
    {
        Debug.Log ("Requested Top Banner");
        getAd(0);
    }

    public static void GetBottomBanner()
    {
        Debug.Log ("Requested Bottom Banner");
        getAd(1);
    }

    public static void GetNative()
    {
        Debug.Log ("Requested Native");
        getAd(3);
    }

    public static void GetAudio()
    {
        Debug.Log ("Requested Audio");
        getAd(4);
    }

    public static void GetVideo()
    {
        Debug.Log ("Requested Video");
        getAd(5);
    }

    public static bool CheckInterstitial()
    {
        Debug.Log ("Checking Interstitial");
        return checkAd(2) == 1;
    }

    public static bool CheckTopBanner()
    {
        Debug.Log ("Checking Top Banner");
        return checkAd(0) == 1;
    }

    public static bool CheckBottomBanner()
    {
        Debug.Log ("Checking Bottom Banner");
        return checkAd(1) == 1;
    }

    public static bool CheckNative()
    {
        Debug.Log ("Checking Native");
        return checkAd(3) == 1;
    }

    public static bool CheckAudio()
    {
        Debug.Log ("Checking Audio");
        return checkAd(4) == 1;
    }

    public static bool CheckVideo()
    {
        Debug.Log ("Checking Video");
        return checkAd(5) == 1;
    }
}
```

2) In a GameObject, when you wish to trigger an ad add the following lines: 

> You need to import System to enable error catching. Add `using System;` to the top of your script.

```csharp

#if UNITY_IPHONE
    if (Application.platform == RuntimePlatform.IPhonePlayer) {
        try{
            RedTroopsSDK.GetInterstitial();
            RedTroopsSDK.GetTopBanner();
            RedTroopsSDK.GetBottomBanner();
            RedTroopsSDK.GetNative();
            RedTroopsSDK.GetAudio();
            RedTroopsSDK.GetVideo();
        } catch (Exception err){
            Debug.Log("SDK does not exist");
        }
    }
#endif

```

4) Add the following lines to check if an advertisement is ready to be shown:

```csharp

#if UNITY_IPHONE
    if (Application.platform == RuntimePlatform.IPhonePlayer) {
        try{
            if(RedTroopsSDK.checkInterstitial()){
                  // Do Something
            }
            if(RedTroopsSDK.checkTopBanner()){
                  // Do Something
            }
            if(RedTroopsSDK.checkBottomBanner()){
                  // Do Something
            }
            if(RedTroopsSDK.checkNative()){
                  // Do Something
            }
            if(RedTroopsSDK.checkAudio()){
                  // Do Something
            }
            if(RedTroopsSDK.checkVideo()){
                  // Do Something
            }
        } catch (Exception err){
            Debug.Log("SDK does not exist");
        }
    }
#endif

```

5) Export your project to iOS project.

6) Follow [Unity iOS SDK](https://github.com/RedTroops/IOS-SDK/wiki/Unity:-iOS-SDK-Integration) documentation for implementation in your exported projects.