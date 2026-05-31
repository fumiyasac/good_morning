# GMOインターネットグループ 技術同人誌 寄稿原稿集

過去にGMOインターネットグループ有志による技術同人誌に寄稿した原稿をまとめたリポジトリです。

## 収録原稿一覧

### 第1章: Androidアプリで見る「あの動き」をSwiftUIで実現してみる試み

`manuscript01.md`

DroidKaigi 2023 公式アプリへのコントリビューションを題材に、Jetpack Compose の NestedScrollView + タブ型レイアウトを活用したUI実装を、SwiftUI で類似した形で実現するアプローチを解説します。

- `PreferenceKey` + `GeometryReader` を活用した ScrollView の Offset 値取得
- `GeometryReader` を利用したタブ型 Header の Animation 処理
- スクロール変化量に連動した Header 要素の折りたたみ表現

### 第2章: 画面遷移処理カスタマイズの基本と宣言的UIにおける考え方の違い

`manuscript02.md`

UIKit を利用した CustomTransition による画面遷移アニメーションのカスタマイズ処理を基本から整理し、SwiftUI・Android・Flutter それぞれにおける類似表現の実現方針についても解説します。

- `UIViewControllerAnimatedTransitioning` / `UIPercentDrivenInteractiveTransition` の基本整理
- Push/Pop・Present/Dismiss それぞれに対応した CustomTransition 実装
- SwiftUI の `matchedGeometryEffect` / Android の Shared Element Transition / Flutter の Hero ウィジェットとの比較

### 第3章: Quick + Nimble で書かれた UnitTest を「swift-testing」に置き換える道標

`manuscript03.md`

Apple が正式サポートするテストフレームワーク「swift-testing」の導入にあたり、「Quick + Nimble + CombineExpectations」で構成された UnitTest を swift-testing へ置き換える際の方針・比較・注意点を解説します。

- `@Test` / `@Suite` / `#expect` を利用したテストコードの基本形
- `SharedExamples` & `itBehavesLike` に代わる swift-testing での共通化アプローチ
- Combine & ObservableObject を前提とした ViewModel のテストコード置き換え例

## 著者

**酒井文也 (Fumiya Sakai)**  

- X (Twitter): [@fumiyasac](https://twitter.com/fumiyasac)
- GitHub: [fumiyasac](https://github.com/fumiyasac)
