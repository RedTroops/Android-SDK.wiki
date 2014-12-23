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
using (AndroidJavaClass javaClass = new AndroidJavaClass("<MAIN-ACTIVITY-CLASS-NAME>"))
{
    using (AndroidJavaObject activity = javaClass.GetStatic<AndroidJavaObject>("mContext"))
    {
        activity.Call("showInterstitialAd");
    }
}
```

An example MAIN-ACTIVITY-CLASS-NAME for RedTroopsTest app is com.RedTroops.RedTroopsTest.TestActivity.

###Java Code

1) In your main activity's `onResume`, call:
```java
	RedTroops.getInstance(this).init(initFinishedListener);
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

2) For unity integration, add a global variable at the top of your class as follows:
```java
	public static Activity mContext;
```
In your activity's `onCreate`, add:
```java
	mContext = this;
``` 
Add a method to your Activity:
```java
	public void showInterstitialAd(){
		RedTroops.getInstance(mContext).showInterstitialAd(mContext);
	}
```

3) In your activity's `onPause`:
```java
	RedTroops.getInstance(this).endSession();
```