###Getting Started

Follow the steps in our [Android SDK Integration](https://github.com/RedTroops/Android-SDK/wiki/Home) until you reach Editing The Source Code section.

You should have:
1) Imported RedTroops SDK.
2) Edited the manifest file.
3) Added redtroops.properties.
4) Added Google Play Services (if you need push notifications integration).
5) Have no compilation errors.

###Unity Code

To show an interstitial ad, add this code:
```csharp
using (AndroidJavaClass cls_UnityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
    {
        using (AndroidJavaObject obj_Activity = cls_UnityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
        {
        obj_Activity.CallStatic("showInterstitialAd");
        }
    }
}
```

To show a banner ad, add this code:
```csharp
using (AndroidJavaClass cls_UnityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
    {
        using (AndroidJavaObject obj_Activity = cls_UnityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
        {
        obj_Activity.CallStatic("showBannerAd");
        }
    }
}
```

An example MAIN-ACTIVITY-CLASS-NAME for RedTroopsTest app is com.RedTroops.RedTroopsTest.TestActivity.

###Java Code

1) In your main activity's `onCreate`, call:
```java
	RedTroops.getInstance(mContext).init(initFinishedListener);
```
Where `initFinishedListener` is a listener to declare as follows:
```java	
	private initFinishListener initFinishedListener = new initFinishListener() {

		@Override
		public void onSuccess() {
			// TODO Do on init success. Most probably showInterstitialAd();
		}

		@Override
		public void onFail() {
			// TODO Do on init failure
		}
	};
```

>Note: You might want to add `RedTroops.getInstance(mContext).showInterstitialAd(mContext);` in your onSuccess()

2) For unity integration, add a global variable at the top of your class as follows:
```java
	public static Activity mContext;
```
In your activity's `onCreate`, add:
```java
	mContext = this;
``` 
Add two methods to your Activity:
```java
	public static void showInterstitialAd(){
		mUnityPlayer.currentActivity.runOnUiThread(new Runnable() {
			
			@Override
			public void run() {
				RedTroops.getInstance(mContext).showBanner(mContext, Gravity.CENTER);
			}
		});
	}
```
```java
	public static void showBannerAd(){
		mUnityPlayer.currentActivity.runOnUiThread(new Runnable() {
			
			@Override
			public void run() {
				RedTroops.getInstance(mContext).showBanner(mContext, Gravity.CENTER);
			}
		});
	}
```

3) In your activity's `onPause`:
```java
	RedTroops.getInstance(mContext).onPause();
```