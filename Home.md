## Getting started
## Integrate flutter

1. Add below dependency in pubspec.yml file
```plaintext
  lemma_sdk:
   git:
      url: https://github.com/lemmatech/lm-flutter-sdk.git
      path: lemma_sdk
```
> This version supports only local integration
2. Run `Pub get`


### Pre-requisite
- Flutter setup
- Add below Platform-specific Dependencies
- use Test pub ID 169, test Banner ad unit:14688,test video ad unit:14687 for testing. 
-serverURL: "http://ads.lemmatechnologies.com/lemma/servad"

### iOS
- Xcode 12.0 & above 
- iOS version 9 & above
- Publisher Id, Ad unit & ad size(Please contact account manager for same)

### Disable ATS
Disable ATS in your iOS project
![image](https://user-images.githubusercontent.com/48747866/153257543-edb96eb8-d965-4fd2-b782-267a9e58a5f8.png)

### Android
* Android Studio Version 3.2.0 or higher.
* Target Android API level 19 or higher.

## Dependencies
#### Add dependencies in Apps gradle file
```
repositories {
    mavenCentral()
    maven {
        url "https://jitpack.io"
    }
}

dependencies {
    implementation 'com.squareup.okhttp3:okhttp:3.11.0'
    implementation 'com.squareup.tape2:tape:2.0.0-beta1'
    implementation 'com.liulishuo.filedownloader:library:1.7.5'
    implementation 'com.squareup.picasso:picasso:2.5.2'
    implementation 'com.google.code.gson:gson:2.8.5'
}
``` 

#### Add permissions in your apps `AndroidManifest.xml` file.
```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

## Banner Ads
```
  void _loadAd() {
    AdRequest request = AdRequest(
        publisherId: "169",
        adunitId: "14688",serverURL: "http://ads.lemmatechnologies.com/lemma/servad");
    // request.switchToVideo = true;
    _bannerAd = BannerAd(
        size: AdSize(width: 320, height: 50),
        request: request,
        listener: BannerAdListener(
          onAdLoaded: (Ad ad) {
            print('$BannerAd loaded.');
            setState(() {
              _isLoaded = true;
            });
          },
          onAdFailedToLoad: (Ad ad, LoadAdError error) {
            print('$BannerAd failedToLoad: $error');
            ad.dispose();
          },
          onAdOpened: (Ad ad) => print('$BannerAd onAdOpened.'),
          onAdClosed: (Ad ad) => print('$BannerAd onAdClosed.'),
        ))
      ..load();
  }
```

## Interstitial Ads
```
  void _createInterstitialAd() {
    InterstitialAd.load(
        request: AdRequest(
            publisherId: "169",
            adunitId: "14687",
            serverURL: "http://ads.lemmatechnologies.com/lemma/servad"),
        adLoadCallback: InterstitialAdLoadCallback(
          onAdLoaded: (InterstitialAd ad) {
            print('$ad loaded');
            _interstitialAd = ad;
            _interstitialAd?.fullScreenContentCallback =
                FullScreenContentCallback(onAdDismissedFullScreenContent: (ad) {
              print('$ad onAdDismissedFullScreenContent');
            }, onAdShowingFullScreenContent: (ad) {
              print('$ad onAdShowingFullScreenContent');
            });
          },
          onAdFailedToLoad: (LoadAdError error) {
            print('InterstitialAd failed to load: $error.');
            _interstitialAd = null;
          },
        ));
  }
```

> For more details check out the sample app

## Enable video
```
<AdRequest>.switchToVideo = true;
```
> Make sure you are using correct video ad unit details after switching to video. 
