CocoaPodsを使ってAdpressoSDK_iOSを導入する
=============

+ CocoaPodsのインストール

`$ sudo gem install cocoapods`

+ Podfileの記述

```
target '{YOUR_PROJECT_TARGET}' do
  pod "AdpressoSDK-ios"
end
```

を追記

+ ライブラリインストール

`$ pod install`
