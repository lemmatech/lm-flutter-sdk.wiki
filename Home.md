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

> Current version only supports iOS

### Pre-requisite
- Flutter setup
- Xcode 12.0 & above 
- iOS version 9 & above
- Publisher Id, Ad unit & ad size(Please contact account manager for same)
-Test pub ID 169 , test Banner ad unit:14688 ,test video ad unit:14687
### Disable ATS
Disable ATS in your iOS project
![image](https://gitlab.com/devsdklemma/lemma-ios-sdk/-/wikis/uploads/8262a1a24ce80c8281ba3c4aae50dab6/image.png)

## Banner Ads
```
  void _loadAd() {
    AdRequest request = AdRequest(
        publisherId: "<PUB_ID>",
        adunitId: "<AD_UNIT_ID>");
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
            publisherId: "12",
            adunitId: "12",
            serverURL: "https://sampleads.free.beeceptor.com/display"),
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
