###Getting Started

Follow the steps in our [Android SDK Integration](https://github.com/RedTroops/Android-SDK/wiki/Home) until you reach Editing The Source Code section.

You should have:
1) Imported RedTroops SDK.
2) Edited the manifest file.
3) Added redtroops.properties.
4) Added Google Play Services (if you need push notifications integration).
5) Have no compilation errors.

###cocos2d-x Code

To show an interstitial ad, add this code:
```cpp
 JniMethodInfo t;
 
 if (JniHelper::getStaticMethodInfo(t,
   "<CLASS-NAME>",
   "showInterstitialAd",
   "()V")) {
  
   t.env->CallStaticVoidMethod(t.classID, t.methodID);
   t.env->DeleteLocalRef(t.classID);
 }
```

An example CLASS-NAME for RedTroopsTest app is TestActivity.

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

2) 
Add a method to your Activity:
```java
	public void showInterstitialAd(){
		RedTroops.getInstance(this).showInterstitialAd(this);
	}
```

3) In your activity's `onPause`:
```java
	RedTroops.getInstance(this).endSession();
```