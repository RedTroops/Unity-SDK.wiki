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

> You need to import System to enable error catching. Add `using System;` to the top of your script.

```csharp

#if UNITY_IPHONE
    if (Application.platform == RuntimePlatform.IPhonePlayer) {
        try{
            this.GetComponent ("RedTroopsSDK").GetComponent ("RedTroopsSDK").SendMessage ("GetInterstitial");
        } catch (Exception err){
            Debug.Log("SDK does not exist");
        }
    }
#endif

```

4) Add the following lines to trigger a banner ad:

```csharp

#if UNITY_IPHONE
    if (Application.platform == RuntimePlatform.IPhonePlayer) {
        try{
            this.GetComponent ("RedTroopsSDK").GetComponent ("RedTroopsSDK").SendMessage ("GetBanner");
        } catch (Exception err){
            Debug.Log("SDK does not exist");
        }
    }
#endif

```

5) Export your project to iOS project.

6) Follow [Unity iOS SDK](https://github.com/RedTroops/IOS-SDK/wiki/Unity:-iOS-SDK-Integration) documentation for implementation in your exported projects.