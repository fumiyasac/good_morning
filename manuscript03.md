# Quick + Nimbleで書かれたUnitTestを「swift-testing」に置き換える道標

(こちらは、GMOインターネットグループ有志による技術同人誌に寄稿した原稿になります。)

## はじめに

GMOペパボ株式会社の「ふみー」こと酒井文也と申します。普段はminne（ミンネ）事業部にて国内最大級のハンドメイドマーケットアプリ「minne」のモバイルアプリ開発に携わっており、現在ではiOS＆Androidアプリ双方の開発を担当しております。最近では、minneのモバイルアプリ開発を中心に据えつつ、過去のバックエンドエンジニアとしての経験を活かし、モバイルアプリに関連するRails実装コード調査やレビュー等も行っております。また、業務外での活動として、モバイルアプリ開発に関連する勉強会への登壇や、技術書同人誌博覧会のコアスタッフを務めています。

これから本題に入ります。最近では、業務での機能開発や個人で取り組んでいるUI実装サンプル開発においてテストコードを記述する際には、Apple公式でサポートされ、Swift5.9から利用可能になった「swift-testing」を積極的に利用する様にしています。「swift-testing」が登場するまでは、元々Appleで提供されていたXCTestや、高度なDSL（Domain-Specific Language）を提供しRuby on RailsのRSpecに類似した書き方が可能なOSSの「Quick + Nimble」を利用してUnitTestを記述した経験がある方もいらっしゃると思います。実際に私も、これまでのiOSアプリ開発におけるUnitTestでは、「Quick + Nimble」を利用した経験が長かったので、慣れ親しんだ書き方ではありましたが、今後はSwift Concurrencyを利用した記述の割合が増える事や、WWDC2024の発表で正式に追加された事もあり、まずは徐々にできる所から少しずつ既存のテストコードを置き換えていくにあたっての所感とポイントになり得る部分を事例を交えて紹介します。

__【swift-testingに関する基本を知る】__

WWDC2024のセッション動画が公開されているので、まずはここから概要の理解を深めていくと良いと思います。Property Wrapperを利用した記述等は最初慣れない時には、違和感があるかもしれませんが、UnitTestを記述した経験があれば、意外とキャッチアップもしやすいと思います。

- **WWDC2024公開資料**
  - Meet Swift Testing
    - https://developer.apple.com/videos/play/wwdc2024/10179/
  - Go further with Swift Testing
    - https://developer.apple.com/videos/play/wwdc2024/10195/

- **公式ドキュメント**
  - https://developer.apple.com/jp/xcode/swift-testing/

- **公式リポジトリ**
  - https://github.com/swiftlang/swift-testing

## Combine & Quick/Nimbleで構成されたUnitTest例

本稿で紹介するUnitTest例ですが、SwiftUIを利用した画面におけるViewModelクラス処理においてCombineをベースとした実装を考え、ここでは`@Published`で定義した変数をSwiftUIのView要素で直接利用できる様な形を想定しています。

ViewModelクラスについては、ObservableObjectを継承したクラスとし、Output（すなわちView要素と双方向にバインディングするための変数）については、`@Publishedとして定義した変数`or`この値を利用したComputed Propertyで定義した変数`を定義する形で、表示対象のView要素がこの変数の値変化に伴って表示状態が変化する形を実装する点がポイントになります。

```swift
// ----------
// NewsViewModel.swift
// → お知らせデータの一覧を取得して画面に表示させる想定のもの
// ----------
final class NewsViewModel: ObservableObject {

  private let api: APIRequestManagerProtocol

  private var cancellables: [AnyCancellable] = []

  // MARK: - NewsViewModelOutputs

  // → `@Published`で定義した変数をそのままOutputとして利用する
  // (1) SwiftUI製のView要素に直接Bindして利用する場合もあります。
  // (2) アクセス修飾子はBindするSwiftUI要素に合わせて変更する場合もあります。 
  // ※要素によってはこの値を利用した「Computed Property」を別途定義して利用する場合もあります。
  @Published private(set) var newsItem: [NewsItem] = []

  // MARK: - Initializer

  init(api: APIRequestManagerProtocol) {

    // MEMO: 適用するAPIリクエスト用の処理
    self.api = api
  }

  // MARK: - NewsViewModelInputs

  // MEMO: APIリクエストを実行してお知らせデータ一覧の取得をするメソッド
  // → お知らせデータ一覧が取得できた場合はSwiftUI側でも利用する`@Published`で定義した変数へ反映する
  func fetchNewsItems() {
    api.getNewsItems()
      .sink(
        receiveCompletion: { completion in
          switch completion {
          case .finished:
            // MEMO: APIから値取得処理が「成功」した際に実行される部分
          case .failure(let error):
            // MEMO: APIから値取得処理が「失敗」した際に実行される部分
          }
        },
        receiveValue: { [weak self] hashableObjects in

          // → お知らせデータ一覧が取得できた場合はSwiftUI側でも利用する`@Published`で定義した変数へ反映する
          self?.newsItem = hashableObjects
        }
    )
    .store(in: &cancellables)
  }    
}
```

このViewModelクラスで想定している処理は、APIからNews記事一覧を取得して表示するだけの比較的シンプルなものですが、`@Publishedとして定義した変数`or`この値を利用したComputed Propertyで定義した変数`に関する最終的な状態に加えて、変数の変化が正しいかを確認したい場合もあるので、Combineを用いたUnitTestを更に便利にするライブラリを組み合わせて記述する事が多かった様に思います。

- **CombineExpectations**
  - https://github.com/groue/CombineExpectations

CombineExpectationsを利用したUnitTestを考える際における重要なポイントは、記録対象とした変数の変化が全て記録されている点`（すなわち、変数のBefore → Afterを追いかける事が可能な点）`にあると思います。この性質を有効活用することで、

- 特定の画面表示に関連するViewModel内部に定義した変数の状態変化が把握可能
- 内部実装の工夫次第ではユーザーからの値入力に伴って変化する値等と連動する別の値変化の検知にも応用可能

といった、細部に対する仕様把握や理解にも繋がると考えています。

前述したViewModelクラスに対して「Quick + Nimble + CombineExpectations」の組み合わせを利用したテストコードを記述する例を考えてみます。紹介しているコードについてはAPI非同期通信処理における成功時のみの抜粋となりますが、実務でのコードでは失敗した場合等の処理についても考慮をした方が良いと思います。

※今回以外の例としては、コメント等の入力処理等をはじめとした、ユーザーからの入力に基づいてViewModel内部の値が変化する様な処理（例. バリデーション処理）等を実行するUnitTest等でも十分に応用可能です。

\clearpage

```swift
// ----------
// APIRequestManagerMock.swift
// → UnitTest利用するお知らせデータの一覧を取得する処理をMock化したもの
// ----------
protocol APIRequestManagerProtocol {
  func getNewsItems() -> AnyPublisher<[NewsItem], Never>
}

final class APIRequestManagerMock: APIRequestManagerProtocol {

  // → API非同期通信処理成功時を想定した返り値を設定する
  func getNewsItems() -> AnyPublisher<[NewsItem], Never> {
    let newsItems = [
      NewsItem(id: 1, title: "夏祭り2023開催のお知らせ", category: "イベント"),
      NewsItem(id: 2, title: "美味しい餃子の販売開始", category: "新商品"),
      NewsItem(id: 3, title: "美味しいプリンの販売開始", category: "新商品")
    ]
    return Just(newsItems)
      .eraseToAnyPublisher()
  }
}

// ----------
// NewsViewModelTests.swift
// → お知らせデータの一覧を取得して画面に表示させる処理をするViewModel処理のUnitTest
// ----------
final class NewsViewModelTest: QuickSpec {

  // MARK: - Override

  override func spec() {

    // MEMO: Quick + NimbleをベースにしたUnitTestを実行する
    describe("#fetchNewsItems") {

      // 期待する初期値 & 実行後に期待する値を定義する
      let emptyItems: [NewsItem] = []
      let expectedNextItems: [NewsItem] = [
        NewsItem(id: 1, title: "夏祭り2023開催のお知らせ", category: "イベント"),
        NewsItem(id: 2, title: "美味しい餃子の販売開始", category: "新商品"),
        NewsItem(id: 3, title: "美味しいプリンの販売開始", category: "新商品")
      ]

      // → NewsViewModelをインスタンス化する際に、想定するAPIリクエストのMockを適用する
      // ※補足: func getNewsItems() -> AnyPublisher<[NewsItem], Never> を想定
      let sut = NewsViewModel(api: APIRequestManagerMock())

      // CombineExpectationを利用してViewModel内の変数:newsItemの変化を記録するようにしたい
      // → 変数:newsItemで`@Published`を利用しているのでこの値変化を記録対象とする
      var newsItemsRecorder: Recorder<[NewsItem], Never>!

      context("API通信処理が成功した場合") {

        // → UnitTest実行前後で実行する処理
        beforeEach {
          newsItemsRecorder = sut.$newsItem.record()
        }
        afterEach {
          newsItemsRecorder = nil
        }

        // 値変化を記録対象とする変数が、期待した変化をすること確認する
        it("初期値:emptyItemsの内容 → 実行後:expectedNextItems となること") {

          // → ViewModel内処理を実行
          sut.fetchNewsItems()

          // 0.16秒間の変化を見て、期待した値変化となることを確認する
          let newsItemsRecorderResult = 
            try! self.wait(for: newsItemsRecorder.availableElements, timeout: 0.16)
          expect(newsItemsRecorderResult).to(equal([emptyItems, expectedNextItems]))
        }
      }
    }
  }
}
```

CombineExpectationsを利用した状態変化を確認する記述の部分が少し独特ではありますが、実際の開発においてUnitTestを書いた経験がある方であれば、基本構成はQuick + Nimbleを利用した馴染みのある形だと思います。それでは、このUnitTestを「swift-testing」を利用して、UnitTestを書き換えるに当たっての方針整理と実装ポイントを説明します。

## Combine & Quick/Nimbleから「swift-testing」へ置き換える際のポイント

【「swift-testing」を利用して書き換える際の前提】

まずは、UnitTestの基本形を「swift-testing」に置き換えていく事をスタートラインとし、最初は比較的簡単なテストコードから着手を進めていき、段階的に少しずつ難しいテストコードを置き換えていく様な方針を想定して進めて行くと良いかと思います。記述方法自体は大きく変わる部分もありますが、まず押さえておきたいポイントとしては、

 1. 基本の形を見比べてみる → 既存のQuick/Nimbleでの記述と比べて具体的に何がどう変化するのか？
 2. Matcher処理部分の記載方法 → 使い慣れたMatcherとの類似点・相違点はあるか？
 3. テストケースを記述する際の変化 → テスト自体を一目でわかり易い形する工夫（Given/When/Thenの形を取る）をするために注意すべき点はあるか？

になると思います。シンプルなテストケースから、まずは「置き換え後の形」を、なるべく基本的な書き方に素直に従いながら実現できる所を目指して取り組むイメージを持っていただくと試しやすいでしょう。

実際に、前述した「Quick + Nimble + CombineExpectations」の組み合わせを利用したテストコードを「swift-testing」で置き換えたコード例はこの様になります。

```swift
// ----------
// APIRequestManagerMock.swift
// → UnitTest利用するお知らせデータの一覧を取得する処理をMock化したもの
// ----------
protocol APIRequestManagerProtocol {
  func getNewsItems() -> AnyPublisher<[NewsItem], Never>
}

final class APIRequestManagerMock: APIRequestManagerProtocol {

  // → API非同期通信処理成功時を想定した返り値を設定する
  func getNewsItems() -> AnyPublisher<[NewsItem], Never> {
    let newsItems = [
      NewsItem(id: 1, title: "夏祭り2023開催のお知らせ", category: "イベント"),
      NewsItem(id: 2, title: "美味しい餃子の販売開始", category: "新商品"),
      NewsItem(id: 3, title: "美味しいプリンの販売開始", category: "新商品")
    ]
    return Just(newsItems)
      .eraseToAnyPublisher()
  }
}

// ----------
// NewsViewModelTests.swift
// → お知らせデータの一覧を取得して画面に表示させる処理をするViewModel処理のUnitTest
// ----------
@Suite final class NewsViewModelTest {

  // MARK: - Property

  // 期待する初期値 & 実行後に期待する値を定義する
  let emptyItems: [NewsItem] = []
  let expectedNextItems: [NewsItem] = [
    NewsItem(id: 1, title: "夏祭り2023開催のお知らせ", category: "イベント"),
    NewsItem(id: 2, title: "美味しい餃子の販売開始", category: "新商品"),
    NewsItem(id: 3, title: "美味しいプリンの販売開始", category: "新商品")
  ]

  // → NewsViewModelをインスタンス化する際に、想定するAPIリクエストのMockを適用する
  // ※補足: func getNewsItems() -> AnyPublisher<[NewsItem], Never> を想定
  let sut = NewsViewModel(api: APIRequestManagerMock())

  // CombineExpectationを利用してViewModel内の変数:newsItemの変化を記録するようにしたい
  // → 変数:newsItemで`@Published`を利用しているのでこの値変化を記録対象とする
  var newsItemsRecorder: Recorder<[NewsItem], Never>!

  // MARK: - Initializer

  init() {
    newsItemsRecorder = sut.$newsItem.record()
  }

  // MARK: - deinit

  deinit {
    newsItemsRecorder = nil
  }

  // MARK: - Function

  @Test @MainActor func fetchNewsItems_Success_EqualToExpectedNextItems() throws {

    // → ViewModel内処理を実行
    sut.fetchNewsItems()

    // → 変数:newsItemが変化した記録を確認する
    // (1) availableElements.get()を利用して内容を取得する
    let newsItemsRecorderResult = try newsItemsRecorder.availableElements.get()

    // (2) 変化の内容がArrayで記録されていること
    // 初期値:emptyItems → 実行後:expectedNextItems
    #expect(newsItemsRecorderResult == [emptyItems, expectedNextItems])
  }
}
```

この様に比較的シンプルなテストコードであれば、すんなりと置き換えていける余地は十分にあると思います。また、両方の基本形を見比べてみますと、UnitTest実行時における事前準備や後始末に関する処理の命名に関する相違点や、「swift-testing」がPropety WrapperやSwift5.9から導入されたMacroを利用した記述になっている点はあれども、UnitTestを組み立てるための基本的な方針や記述の形は結構似ている点はありそうだという所感を持ちました。

```swift
// ----------
// 「Quick + Nimble」利用時のテストケース雛形例
// ----------
describe("#fetchNewsItems") {
  …
  context("API通信処理が成功した場合") {
    …
    it("初期値:emptyItemsの内容 → 実行後:expectedNextItems") {
      …
    }
  }
}

↓↓↓↓↓↓↓↓↓↓ この様に考えてみる ↓↓↓↓↓↓↓↓↓↓

// ----------
// 「swift-testing」利用時のテストケース雛形例
// ----------
@Test @MainActor func fetchNewsItems_Success_EqualToExpectedNextItems() throws {
  // … 「Quick + Nimble」利用時の describe または context に該当する処理
}

// 補足: UnitTestを構築する際のポイント
// (1) describeを入れ子にする際は@Suite内にクラスや構造体を準備
// (2) テストに必要な変数・Mock・Stub等を定義する部分は意外と似ている
```

「Quick + Nimble」を利用する際は`describe ~ context ~ it`の様な流れで、Given/When/Thenの形を取っているのに対し、「swift-testing」を利用する際は1つメソッドの中にこれらの処理が入る様な形になるので、どの様なケースに対するテストコードであるかをわかりやすく示す際には、まずはメソッド名や内部処理で利用する変数名等から工夫する様に心がけて行くと良さそうに思います。

## 応用的なQuick/Nimbleの記述を「swift-testing」へ置き換える際のヒント

ここからは、私が業務や個人開発の中で「Quick + Nimble」で記述されたテストコードを「swift-testing」へ置き換える過程の中で、少し悩んでしまった部分について紹介します。「Quick + Nimble」を利用したテストコードでは、異なるテストケースではあるけれども比較項目（`describe ~ context ~ it`の中でも`context ~ it`または`it`に該当する部分）を共通化して使い回す用途で利用可能な、`SharedExamples`＆`itBehavesLike`を利用した記述が利用可能です。こちらは、Ruby on RailsにおけるUnitTestでよく利用するRSpecでも同様の記述をサポートしています。

```ruby
# Ruby on Railsで利用するRSpecにおける`shared_examples`と`it_behaves_like`の簡単な例

# 1. 比較項目を共通化して切り出す
# → itの部分ないしはcontext〜itの部分を共通化して名前をつけて管理する。
RSpec.shared_examples 'start_wonderful_event' do
  it '何かすごいイベントが始まる' do
    # expect ... で期待する結果を記載する
  end
end

# 2. 任意のテストケースで切り出した比較項目を適用する
# → shared_examplesで共通化したテストコードを呼び出す。
# → 該当呼び出したいshared_examplesにつけた名前を付与する。
describe 'Wonderful Event' do
  let(:event) { create(:event) }
  # 個別にitを書くのではなく定義したshared_examplesを呼び出す
  it_behaves_like 'start_wonderful_event'
end
```

この様に、`SharedExamples`＆`itBehavesLike`を利用したコードの共通化によって、テストコードをうまく整理できる効果もありますが、「swift-testing」ではこの機能に該当するものは現時点でなさそうでしたので、シンプルに類似した形を実現したい場合には下記の様な形で対応すると良さそうに思います。

```swift
// ----------
// 前提条件:
// → Edibleプロトコル準拠の場合はTrue・そうでなければFalse
// → Mackerel / Cod の構造体はEdibleプロトコルに準拠する
// ----------

// ----------
// 「Quick + Nimble」利用時のit部分の共通化例
// ----------
final class DolphinTest: QuickSpec {

  // MARK: - Override

  override func spec() {

    describe("イルカが食べて幸せになるものを調べるテスト") {

      // sharedExamplesを利用してitの部分を共通化する
      // → Closureでテスト対象のものを引き渡した後に期待する答えか否かを確かめる

      // テスト対象のcontext部分を組み立てる
      // → itBehavesLikeの名前 = sharedExamplesで定義した名前の形にする
      context("鯖(サバ)を食べる場合") {
        itBehavesLike("イルカが食べるもの") { 
          Mackerel() // True
        }
      }
      context("鱈(タラ)さんを食べる場合") {
        itBehavesLike("イルカが食べるもの") { 
          Cod() // True
        }
      }
    }
  }
}

// MARK: - sharedExamples

sharedExamples("イルカが食べるもの") { (sharedExampleContext: @escaping SharedExampleContext) in
  it("イルカが食べて幸せになること") {
    // … ※ 比較項目を判定するための処理 …
  }
}

↓↓↓↓↓↓↓↓↓↓ この様に考えてみる ↓↓↓↓↓↓↓↓↓↓

// ----------
// 「swift-testing」利用時のit部分の共通化例
// ----------

@Suite final class DolphinTest {

  ... ※途中省略 ...

  // MARK: - Function

  @Test @MainActor func DolphinEats_Mackerel_Happy() {

    // … UnitTestを実行するために必要な処理があれば記載する …

    checkDolphinEatsFish(fish: Mackerel())
  }

  @Test @MainActor func DolphinEats_Cod_Happy() {

    // … UnitTestを実行するために必要な処理があれば記載する …

    checkDolphinEatsFish(fish: Cod())
  }

  // MARK: - Function

  private func checkDolphinEatsFish(fish: Edible) {

    // … ※ 比較項目を判定するための処理 …
  }
}

// 補足: 共通化したい比較項目を構築する際のポイント
// (1) shearedExampleに相当する部分はprivateメソッドでまとめる
// (2) 処理に応じて引数をClosureする等の工夫をしてみる
```

## まとめ

最初の段階ではあくまで試験的な導入から始めましたが、2024年9月にリリースされたXcode16で正式にサポートされた事もあり、今後の機能追加やサポートに期待をしています。個人的には、従来から描き慣れた「Quick + Nimble」を利用したUnitTestの記述と比べると、`SharedExamples`＆`itBehavesLike`の様に以前に利用経験がある機能がない等、細かな点でのもどかしさを感じる事はあれども、全体的には直感的な書き方が可能な点やAppleが公式にサポートをしている点を鑑みると、とても親しみ易く今後は徐々に置き換わっていく可能性はありそうに思います。

私自身もまだ、「swift-testing」で備わっている「並列テスト」、「パラメタライズテスト」、「強力かつ便利なMacroの機能」等をまだ完全に使いこなせている訳ではないので、今後もより一層実践を積み重ねていく事によって、知見を増やしながら業務でしっかりと活かせる形を実現するために、積極的な活用をしていきたいと考えております。