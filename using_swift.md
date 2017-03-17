Swiftプロジェクトの場合
=============

Bridgeing-Headerが必要ですのでその手順をおしらせします。

Bridgeing-Headerを追加する以外は通常の方法と一緒です。

+ {some_name}_Bridgeing-Header.hファイルを作成

+ 作成したファイルにHeaderファイルを記述

```
#import "AdLantisConversion.h"
#import "AdpressoView.h"
#import "AdpressoAdManager.h"
#import "AdpressoInterstitialAd.h"
#import "AdpressoTargetingParameters.h"
```
