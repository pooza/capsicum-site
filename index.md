---
title: capsicum
---

<img src="/logo.png" alt="capsicum" width="256" height="128">

# capsicum

## capsicumとは？

Mastodon / Misskey / Akkoma（Pleroma 系）対応の Fediverse クライアントアプリです。

capsicum が提案するのは、アプリ単体の体験ではなく、サーバーとの一体感です。[プリセットサーバー](/preset-servers)では、サーバーサイド拡張との連携により、アニメ実況支援をはじめとした独自機能が利用できます。この一体感こそが capsicum の存在意義です。

どなたでもお使いいただけますが、開発の優先順位は[プリセットサーバー](/preset-servers)のメンバーにとっての利便性が最優先です。外部サーバーのユーザーに対するサポートや、[プリセットサーバー](/preset-servers)で使用していないバージョン・フォークへの対応は保証しません。

コードの大半は [Claude Code](https://claude.ai/claude-code) によって書かれています。

[![Get it on Google Play](https://img.shields.io/badge/GET_IT_ON-Google_Play-000000?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=net.shrieker.capsicum)
[![Download on the App Store](https://img.shields.io/badge/Download_on_the-App_Store-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/jp/app/capsicum/id6760206608)
[![Download on the Mac App Store](https://img.shields.io/badge/Download_on_the-Mac_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/jp/app/capsicum/id6760206608)
[![Linux AppImage](https://img.shields.io/badge/Linux-AppImage-000000?style=for-the-badge&logo=linux&logoColor=white)](/desktop#linux)
[![Get it from Microsoft](https://img.shields.io/badge/Get_it_from-Microsoft-000000?style=for-the-badge&logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9np2gr7m2w6p)

- [プリセットサーバー](/preset-servers)
- [プッシュ通知](/push-notification)
- [ナウプレ](/now-playing)
- [デスクトップ版](/desktop)
- [FAQ](/faq)

## モロヘイヤ連携

capsicum の開発動機の中心にあるのは、[プリセットサーバー](/preset-servers)で運用している [mulukhiya-toot-proxy](https://github.com/pooza/mulukhiya-toot-proxy)（以下、「モロヘイヤ」）への対応です。

モロヘイヤは利用者数の少ないサーバーサイド拡張であり、これに対応した既存のクライアントアプリは存在しません。それは利用者数を考えれば当然のことですが、自分にとっては最も欲しい機能です。capsicum は、まずその不足を埋めるために作られました。

## 特徴的な機能

### デッキ表示（マルチカラム）

v2.0 より、タイムラインを列として横に並べて表示できます。

- ホーム・ローカル・ハッシュタグ・カスタムフィード（リスト）・通知・検索・スレッド・プロフィールなどを、好きな順に並べられます。
- 列ごとにアカウントを割り当てられるので、別のアカウント・別のサーバーのタイムラインを並べて眺められます。
- スマートフォンの画面幅でも利用できます。列は横にスワイプして送るほか、列の一覧から直接移動できます。
- 最後に見ていた列と、デッキ表示 / タブ表示のどちらを開いていたかを覚えています（v2.1〜）。
- タブ表示と同じドロワー（メニュー）から、保存した投稿・カスタムフィード（Misskey ではお気に入り・リスト）・予約投稿などへ届きます。列をロックして、うっかり閉じないようにもできます（v2.2〜）。
- 列の中を縦にスクロールすると、その列にフォーカスが移ります。読んでいた列のアカウントで、そのまま簡易投稿バーから書けます（v2.5〜）。
- 投稿画面と簡易投稿バーの入力欄に、投稿先のサーバー名が出ます。複数のアカウントを使っていても、送る前に投稿先を確かめられます（v2.5〜）。サーバーのアイコン（favicon）でも見分けられます（v2.6〜）。
- ライブ更新が止まった列には、帯と「再接続」ボタンが出ます。見ていない列が止まっていても気付けます（v2.7〜）。
- ロックしていない列を、まとめて閉じられます（v2.7〜）。
- デッキの画面全体に、背景画像を 1 枚敷けます（v2.8〜）。
- すべてのアカウントのお知らせを、1 つの列でまとめて見られます（v2.9〜）。
- 間が空いてから投稿するとき、投稿先のアカウントを確かめられます。設定でオンにした人だけに出ます（v2.9〜）。
- メニューバーの「アカウント」と「移動」は、フォーカス中の列のアカウントで動きます（v2.10〜）。
- 列が並んで見える広い幅でも、列の一覧を出せます。設定でオンにした人だけに出ます（v2.14〜）。列の一覧の右端から、ロックしていない列をまとめて閉じられます（v2.14〜）。

### Mastodon/Misskeyの本来機能

日常的に使用する基本機能は概ね完備しています。

- 予約投稿
  - MastodonではWebUIから投稿できませんが、capsicumを使えば投稿できます。
- 引用投稿
  - Mastodon ・ Misskey 両対応
  - Mastodon で、Misskey からの引用も引用として表示します（v2.4〜）。
- 投稿の既定（公開範囲・閲覧注意・言語・引用の許可）と、アイコン・ヘッダーの説明（ALT）の設定（Mastodon・v2.4〜）
- プライバシーとつながりやすさの設定（フォローの承認制・おすすめや検索への掲載・フォロー / フォロワーの一覧の公開範囲など。項目はサーバーによって違います・v2.13〜）
- 絵文字ピッカー
  - カスタム絵文字・Unicode絵文字共に、キーワード検索に対応
- 複数ハッシュタグの条件つきタイムライン（Mastodon「上級者」WebUIの機能）
  - 「すべて含む」「いずれかを含む」「含まない」を組み合わせられます（v2.2〜）。
- 会話（スレッド）のミュート、特定の相手のブースト / リノートだけのミュート（v2.2〜）
- フィルター（Mastodon・Akkoma は v2.18〜）・ワードミュート（Misskey）の作成・編集（v2.3〜）
  - Mastodon のフィルターは、設定した適用先（ホーム・通知・公開タイムラインなど）でだけ効きます。
- 削除して再編集
  - 元の投稿の設定（返信先・公開範囲・「ローカルのみ」・言語・投票・引用の許可）を引き継いで書き直せます。
- 一覧と管理
  - ブロック・ミュート、フォローリクエスト、フォロー中のハッシュタグ、いいね、保存した投稿、引用など、これまで WebUI を開く必要のあった一覧をアプリ内で確認・操作できます（一部は Mastodon のみ）。
- 相手と投稿の状態が分かる表示
  - 引っ越し済み・凍結・サイレンスされたアカウントに印が出ます。フォローしているのに投稿が届かない相手を、プロフィールを開いた時点で見分けられます。
  - 編集された投稿には鉛筆のアイコンが出ます。
- 通知の一覧に、各サーバーのお知らせも並びます（v2.7〜）。
- 通報に、分類と違反したサーバーのルールを添えられます（Mastodon・v2.7〜）。
- チャンネルを探す・フォローする・作る・編集することができます（Misskey・v2.8〜）。
- 本文のリンクを、専用アプリで開けます。サービスごとに、ブラウザで開くように変えられます（iOS・Android・v2.8〜）。
- Play を「いつもの」（自分の Play といいねした Play）から開けます。検索と、自分の Play の削除もできます（Misskey・v2.9〜）。
- アイコンデコレーションを選んで付け外しできます（Misskey・v2.9〜）。位置・角度・左右反転も調整できます（v2.11〜）。実況のために付いたデコを見分けて外せます（対応したサーバーのみ・v2.15〜）。
- アンテナを作る・編集する・削除することができます（Misskey・v2.10〜）。
- ギャラリーを「人気 / 新着」で眺められ、投稿にいいねできます（Misskey・v2.14〜）。
- 引用の中のリンクとプレビューカードを、そのまま押して開けます（v2.10〜）。
- クリップを作る・編集する・削除することができます。投稿のメニューから、クリップに入れたり外したりもできます（Misskey・v2.11〜）。ほかの人のクリップを見て、お気に入りに追加できます（v2.15〜）。
- 絵文字リアクションを付けられます（Misskey・Akkoma は v2.18〜）。
- Wrapstodon（年間まとめ）を開けます（Mastodon・v2.18〜）。
- [プッシュ通知](/push-notification)

### 独自機能

以下は[プリセットサーバー](/preset-servers)等、[モロヘイヤ](https://github.com/pooza/mulukhiya-toot-proxy)導入済みサーバーで有効になる主要な機能です。

- 文末ハッシュタグの管理
  - 「削除してタグづけ」「お気に入りタグ」「タグセット」など、投稿の文末に付けるハッシュタグを素早く編集・付け替えできます。アニメ実況での作品名・キャラ名のタグ付けを支える、capsicum の中心的な機能です。
- 劇中ワードサジェスト
  - 管理人が前もって準備したアニメ作品について、その作品特有の固有名詞を高速に入力できます。
- エピソードブラウザ
  - アニメ作品のサブタイトル一覧を表示したり、その回での実況を行ったりできます。
- [ナウプレ](/now-playing)（NowPlaying共有）
  - Apple Music や Spotify など、再生アプリの「共有」から capsicum を選択
  - 投稿画面の「♪」アイコンをタップ
  - v2.1 より、再生中の曲のアートワークを画像として自動で添付します。macOS では、ミュージックアプリに登録してある絵をそのまま使います（v2.2〜・iOS は v2.3〜）。
  - macOS では、Spotify のデスクトップアプリで再生中の曲も取れます（v2.3〜）。
  - Windows でも、再生中の曲のジャケット画像を添付します（v2.4〜）。
  - モロヘイヤのないサーバーでも、一部の機能は利用可
- 画像トリミング・回転・レイヤー編集
  - 添付する画像に、文字・カスタム絵文字のスタンプ・端末の画像を重ねられます。
  - v2.0 より、重ねたものをレイヤーとして扱えます。位置・大きさ・回転・不透明度・重ね順を後から編集でき、下書きにも残ります。
- 絵文字ピッカー
  - MisskeyのWebUIで設定した絵文字パレットを、ワンタッチで同期します。
- 猫化（isCat）
  - Misskey上で猫として設定されたアカウントは、そのサーバーの外でも猫として振る舞います。
- 設定のバックアップ
  - 表示・動作・履歴などの設定と、使用中のアカウントの一覧をファイルに書き出し、別の端末で読み込めます。スマートフォンでも利用できます。
  - タブの構成・ピン留めしたハッシュタグ・リストの並び・絵文字パレット・アカウントの色といった、アカウントごとの設定も引き継げます。
  - **ログイン情報（トークン）は含みません。** 読み込んだアカウントは「未接続」として一覧に並び、タップしてログインし直すと使えるようになります。
- 他、各種実況支援

## 開発の優先順位について

capsicum は個人開発のアプリです。開発の最優先事項は、[プリセットサーバー](/preset-servers)のメンバーにとっての使い勝手です。

それ以外のサーバーのユーザーにもお使いいただけますが、機能要望やバグ報告の優先順位は、上記のコミュニティに直接関わるものが先になります。ご了承ください。

## サーバー互換性

capsicum は最新の Mastodon / Misskey の API に対して実装しています。古いバージョンのサーバーに対する互換処理は行いません。

ソフトウェアの更新を怠っているサーバーは、セキュリティや安定性の面でも信頼性に欠けると考えています。capsicum がそうしたサーバーへの対応に開発リソースを割くことはありません。

フォーク（Mastodon / Misskey の派生ソフトウェア）についても、本家 API との互換性を維持するのはフォーク側の責任です。capsicum 側でフォーク固有の対応は行いません。

Pleroma 系（Akkoma）のサーバーは、Mastodon と共通の API の範囲で使えるようにしています（v2.12〜・プッシュ通知は v2.13〜）。絵文字リアクションやフィルターの作成にも対応しました（v2.18〜）。ほかの Akkoma 独自の機能にも、段階的に対応していく予定です。

## 開発について

- capsicum のコードの大半は [Claude Code](https://claude.ai/claude-code)によって書かれています。
- Fediverse クライアント [Kaiteki](https://github.com/Kaiteki-Fedi/Kaiteki) の Adapter パターンとモデル構造を参考にしています。
  - 開発は終了しており、アーカイブ済み。
- ライセンスは [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) 

## 最新リリース

**v2.18.0**（2026-12-18）では、Akkoma で絵文字リアクションを付けて、見られるようになりました。フィルターも capsicum から作れるようになりました。デフォルトハッシュタグのあるサーバーでは、ローカルのタイムラインを「このコミュニティ」と呼ぶようにしました。全 5 プラットフォーム（iOS・Android・macOS・Windows・Linux）で公開済みです。

- **絵文字リアクション**（Akkoma）: 投稿にリアクションを付ける・外す、誰が付けたかを見る、通知とプッシュ通知を受け取る、ができます。
- **フィルター**（Akkoma）: capsicum から作成・変更・削除できます。Web の設定の「単語フィルタ」も読み込んで、当たった投稿を隠します。
- **「このコミュニティ（#タグ）」**: [プリセットサーバー](/preset-servers)のように、デフォルトハッシュタグを使っているサーバーのローカルタイムラインの呼び名です。
- **Wrapstodon（年間まとめ）**（Mastodon）: まとめが作れる時期は、ドロワーから開けます。「年間まとめ」の通知をタップしても開きます。
- ほかに、フィルターを自分の投稿に当てないようにし、デスクトップ版で Akkoma の 2 つめのアカウントを足せなかった問題などを直しました。

2.0 はメジャーアップデートで、デッキ表示（マルチカラム）・[プリセットサーバー](/preset-servers)以外への[プッシュ通知](/push-notification)・添付画像のレイヤー編集の 3 つを加えています。

すべての変更は GitHub のリリースページ（[v2.18.0](https://github.com/pooza/capsicum/releases/tag/v2.18.0) / [v2.17.0](https://github.com/pooza/capsicum/releases/tag/v2.17.0) / [v2.16.0](https://github.com/pooza/capsicum/releases/tag/v2.16.0) / [v2.15.0](https://github.com/pooza/capsicum/releases/tag/v2.15.0) / [v2.14.0](https://github.com/pooza/capsicum/releases/tag/v2.14.0) / [v2.13.0](https://github.com/pooza/capsicum/releases/tag/v2.13.0) / [v2.12.0](https://github.com/pooza/capsicum/releases/tag/v2.12.0) / [v2.11.0](https://github.com/pooza/capsicum/releases/tag/v2.11.0) / [v2.10.0](https://github.com/pooza/capsicum/releases/tag/v2.10.0) / [v2.9.0](https://github.com/pooza/capsicum/releases/tag/v2.9.0) / [v2.8.1](https://github.com/pooza/capsicum/releases/tag/v2.8.1) / [v2.8.0](https://github.com/pooza/capsicum/releases/tag/v2.8.0) / [v2.7.0](https://github.com/pooza/capsicum/releases/tag/v2.7.0) / [v2.6.0](https://github.com/pooza/capsicum/releases/tag/v2.6.0) / [v2.5.0](https://github.com/pooza/capsicum/releases/tag/v2.5.0) / [v2.4.1](https://github.com/pooza/capsicum/releases/tag/v2.4.1) / [v2.4.0](https://github.com/pooza/capsicum/releases/tag/v2.4.0) / [v2.3.0](https://github.com/pooza/capsicum/releases/tag/v2.3.0) / [v2.2.0](https://github.com/pooza/capsicum/releases/tag/v2.2.0) / [v2.1.0](https://github.com/pooza/capsicum/releases/tag/v2.1.0) / [v2.0.0](https://github.com/pooza/capsicum/releases/tag/v2.0.0)）にあります。

### ダウンロード

[![Get it on Google Play](https://img.shields.io/badge/GET_IT_ON-Google_Play-000000?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=net.shrieker.capsicum)
[![Download on the App Store](https://img.shields.io/badge/Download_on_the-App_Store-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/jp/app/capsicum/id6760206608)
[![Download on the Mac App Store](https://img.shields.io/badge/Download_on_the-Mac_App_Store-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/jp/app/capsicum/id6760206608)
[![Linux AppImage](https://img.shields.io/badge/Linux-AppImage-000000?style=for-the-badge&logo=linux&logoColor=white)](/desktop#linux)
[![Get it from Microsoft](https://img.shields.io/badge/Get_it_from-Microsoft-000000?style=for-the-badge&logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9np2gr7m2w6p)


### Linux 版の導入

ワンライナーで完結します。

```bash
curl -fsSL https://capsicum.shrieker.net/install.sh | bash
```

詳細な導入手順は [デスクトップ版について](/desktop) をご覧ください。


## ロードマップ

直近では信頼性・使い勝手の改善に継続的に取り組んでいます。詳細は [GitHub Milestones](https://github.com/pooza/capsicum/milestones) をご覧ください。

v2.0 で、予告していた 3 つの柱（デッキ表示・添付画像のレイヤー編集・外部サーバー向けのプッシュ通知）を提供しました。今後は 2.x 系で、不具合の修正・ご要望への対応と、Mastodon / Misskey / Akkoma の機能のうちまだ capsicum から使えないものの追加を続けます。

## コミュニティ

capsicum についてのご意見・ご要望・不具合報告は、[問い合わせフォーム](https://contact.capsicum.shrieker.net)からお送りください。ユーザー登録は不要です。

Fediverse のアカウントをお持ちの方は、[PieFed コミュニティ](https://pf.korako.me/c/capsicum)でも受け付けています。

Fediverse 上の任意のアカウントから `@capsicum@pf.korako.me` にメンションすると、コミュニティに投稿が届きます。[mulukhiya-toot-proxy](https://github.com/pooza/mulukhiya-toot-proxy)（モロヘイヤ）導入済みサーバーでは、このメンションに対して自動的に `#capsicum` ハッシュタグが付与されます。

## リンク

- 開発・運営: [有限会社ビーショック](https://www.b-shock.co.jp)
- 開発者: [@pooza@mstdn.b-shock.org](https://mstdn.b-shock.org/deck/@pooza)
- [GitHub](https://github.com/pooza/capsicum)
- [お問い合わせ](https://contact.capsicum.shrieker.net)
- [FAQ](/faq)
- [利用規約](/terms)
- [プライバシーポリシー](/privacy-policy)
- [特定商取引法に基づく表記](/tokushoho)
- [子どもの安全基準](/child-safety-standards)
