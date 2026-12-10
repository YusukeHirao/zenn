---
title: "OSS開発者が取り組めるウェブサステナビリティを調べる"
emoji: "🖖"
type: "idea" # tech: 技術記事 / idea: アイデア
topics: ["sustainability", "oss", "markuplint"]
published: true
---

[ウェブサステナビリティ Advent Calendar 2026](https://adventar.org/calendars/12785) 11日目の記事。

持続可能性という言葉を聞いたときに真っ先に思い浮かんだのは「継続していくこととはなんだろう？」という疑問。「持続」と「継続」。言葉のニュアンスの違いはさておき、連想的に、昔から一つのことをコツコツ続けるのが苦手だったり、飽き性な性格の自分が、続けることのヒントみたいなのを学べるんじゃないか、と踏んだのが、この[Web Sustainability Guidelines](https://www.w3.org/TR/web-sustainability-guidelines/)（以下WSG）だ。

…カッコつけた言い方をしたけど、関心が向いたのはつい先日で、アドベントカレンダー空いてるんだったら、調べってみっか、といったノリである。きっかけを作ってくれたmaihaさんありがとう。

https://x.com/mt_dew2/status/2127320351348761064

## OSSを継続する

OSS活動として[Markuplint](https://markuplint.dev/ja/)の開発は、来年で10年を迎える。[3年の停滞期を乗り越え](https://note.com/yusukehirao/n/n05848ea449aa)、AIのお世話になりながらなんとかやっている。

よ〜く続いたなぁ〜と思うと共に、ここまで来たら続けたいなぁという希望と、続けて良いものかという疑問と、続けるのを望まれているのかという不安と、そして、続けていくことの「**リスク**」に恐怖を覚える。

そのリスクは言うまでもなく、サプライチェーン攻撃をはじめとした、セキュリティインシデントだ。

2026年のフロントエンドカンファレンス福岡にて、[Jxck](https://jxck.io/)さんの[Web エコシステムとサイバースペース地政学](https://frontend-conf.fukuoka.jp/2026/speakers/jxck?hl=ja)を現地で聞いて、それはそれは考えさせられた。

地殻変動の起こるエコシステムの中で、自分がその危険に晒されることよりも、Markuplintを通じて、知らず知らずに誰かの環境に時限爆弾を仕掛けていたらどうしようという恐怖の方が勝ったのだ。

セキュリティとサステナビリティには深い関係があるようで、WSGを調べてみると、セキュリティに関する関連項目が多いことがわかる^[全71ガイドラインのうち29件（約4割）]。改めて考えてみると当然で、「問題の多いサービスや製品なんて誰も使わなくなる」から、その問題をいかに減らし続けることが、それの持続可能性につながるわけだ。

> Security measures may require additional resources, but these protections support the long-term reliability and trustworthiness of digital products and services.

引用: WSG Guideline Considerations [A.3 Security](https://www.w3.org/TR/web-sustainability-guidelines/#security)

「セキュリティ対策には追加の資源が必要になる場合があるが、こうした保護は、デジタル製品およびサービスの長期的な信頼性と信用を支える。」とある。

なるほど。**長期的な信頼性と信用を支える**。つまり、そういうことだ。

長く続けるには**信用されることをしなさい**、と。

## OSSで出来ること

そりゃそうだよねぇ！と思いつつも、じゃあ実際にOSS開発を続けていく上で、セキュリティはもちろんのこと、WSGとしては何を求めているのかを見てみる。

その前に私が考えるサステナビリティに関連しそうなことを挙げてみる。

- 電力消費を抑える
- ストレージなどの資源を抑える
- 他人の人生を脅かさない（？）


そのためには、

- 実行時の無駄な処理を減らす
- 実行時のCPU使用率を減らす
- ファイルサイズを減らす
- 無駄にCIを回さない
- 開発にかける時間を減らす
- 開発時に消費する電力を減らす
- 危険なコードを紛れ込ませないようにする
- バグのせいで利用者のリソースを奪わないようにする

とか？かな？

さあ、答え合わせをしてみよう。OSS開発に、直接的・間接的に関係がありそうなものを調べてみた。

| ガイドライン（原文）                                                                             | 日本語訳（※AIによる）                          | OSSプロジェクトとの関連（私の解釈）                             |
| -------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------- |
| 2.1 Identify, assess, disclose, review, and mitigate sustainability impacts            | 持続可能性への影響を特定、評価、開示、見直し、軽減する   | **地球レベルでプロダクトがどんな影響があるのか評価する**              |
| 2.7 Make deliverables understandable and reusable                                      | 成果物を理解しやすく、再利用可能にする           | **OSSの思想そのままじゃん**                           |
| 2.15 Audit and test for bugs or issues requiring resolution                            | 解決が必要なバグや問題を監査・テストする          | **UXも含んだ評価・テストをちゃんとし続けよう**                  |
| 2.17 Provide cross-platform compatibility support                                      | クロスプラットフォームの互換性をサポートする        | **互換性のルールをちゃんと決めて運用しろ**                     |
| 3.1 Set goals based on performance and energy impact                                   | 性能とエネルギーへの影響に基づいて目標を設定する      | **しげんをだいじに**                                |
| 3.2 Minify and remove unused code                                                      | コードを最小化し、未使用コードを削除する          | **ダイエットしろ**                                 |
| 3.4 Avoid redundancy and duplication in code                                           | コードの冗長性と重複を避ける                | **最適に無駄を省け**                                |
| 3.12 Use dependencies sparingly and maintain them                                      | 依存関係を必要最小限に抑え、保守する            | **依存の問題と向き合え**                              |
| 3.14 Use the most efficient solution for your service                                  | サービスに最も効率的な解決策を用いる            | **（それぞれ大切なのはわかるんだけど、ちょっと多目的過ぎて手に負えないんだけど）** |
| 3.15 Use the latest stable language version                                            | 言語の最新安定版を使用する                 | **いい言語を選んで最新版をつかえ**                         |
| 4.5 Avoid maintaining unnecessary virtualized environments or containers               | 不必要な仮想化環境やコンテナの維持を避ける         | **こんまり**                                    |
| 4.6 Use automation wisely                                                              | 自動化を賢明に活用する                   | **きかいにまかせろ**                                |
| 4.8 Back up critical data at routine intervals                                         | 重要なデータを定期的にバックアップする           | **OSSの場合、Gitで管理しておけば満たせそう…**                |
| 5.5 Calculate the environmental impact                                                 | 環境への影響を算出する                   | **OSSのレゾンデートルを考えさせられる**                     |
| 5.6 Define clear organizational sustainability goals and metrics                       | 組織の明確な持続可能性の目標と指標を定める         | **ゴールを定めて進捗公開**                             |
| 5.7 Validate web sustainability efforts through external verification                  | 外部検証によってウェブサステナビリティの取り組みを検証する | **だ、だれに頼めるんすか、これ…**                         |
| 5.8 Ensure transparent sustainability reporting                                        | 透明性のある持続可能性報告を確保する            | **サボらず嘘つくなってことかな…**                         |
| 5.10 Follow a product management and maintenance strategy                              | 製品管理および保守戦略に従う                | **続けられる体制をつくれ**                             |
| 5.11 Implement continuous improvement procedures                                       | 継続的な改善手順を実施する                 | **時間の使い方**                                  |
| 5.12 Document updates and evolutions                                                   | 更新と発展を文書化する                   | **ちゃんとドキュメント書け**                            |
| 5.13 Evaluate if a digital product or service is necessary                             | デジタル製品・サービスの必要性を評価する          | **続・OSSのレゾンデートル**                           |
| 5.15 Share economic benefits                                                           | 経済的利益を分配する                    | **スポンサー費、使い方ちゃんと考えますッ！**                    |
| 5.16 Share decision-making power with affected parties                                 | 影響を受ける関係者と意思決定権を共有する          | **Issue/Discussionちゃんと読みます**                |
| 5.17 Use Diversity, Equity, Justice, Inclusion (DEJI) practices                        | 多様性、公平性、正義、包摂性に関する取り組みを実践する   | **DEJI、ちゃんと考えよう**                           |
| 5.19 Establish responsible practices around AI and emerging or disruptive technologies | AIや新興・破壊的技術に関する責任ある慣行を確立する    | **倫理観をもってAIを使う**                            |
| 5.20 Adopt responsible financial practices                                             | 責任ある財務慣行を採用する                 | **良くない企業からスポンサーを受けない**                      |
| 5.22 Plan for a digital product or service's care and end-of-life                      | デジタル製品・サービスの維持と終了を計画する        | **OSSの終わらせ方**                               |
| 5.24 Define performance, environmental, and human budgets                              | 性能、環境、人的資源の予算を定める             | **続けるための環境・金・人を考える**                        |
| 5.25 Use and contribute to open source                                                 | オープンソースを利用し、貢献する              | **自身もだけど、エコシステムも考える**                       |
| 5.26 Create a business continuity and disaster recovery plan                           | 事業継続計画と災害復旧計画を策定する            | **インシデント対応計画を考えておく**                        |


あっ…（めまい）思ったより、ずいぶん広い…。

WSGはOSS開発だけにあるわけでは当然ないので、だいぶ解釈が、OSS開発（しかも渡しの場合はひとりメンテナーの個人開発）都合にはなっている。まだまだしっかり読み込めているわけじゃないので、ファーストインプレッションとしての感想ということを留意いただきたい。

最初に予想していたものから、まあそこまで大きく外してはいないか？とは思いつつも、WSGの特徴というか、サステナビリティという概念自体が、本当に地球規模・人類規模での取り組みを要求しているんだなあというは改めて感じている。

OSSに限らず、サービス・製品そのものへの取り組みはもちろん、それを取り巻く組織や環境についてまで考えないといけない。尤もなんだけど、ちゃんと考えようとすると、その大きさにくらくらしてしまう…。

面白いと思ったのは、競合も含めてのエコシステムへの貢献だ。そして、自信の提供するサービスの必要性まで問うのは「ええ…そこまでするぅ？ちょっと残酷すぎません？」とも思ったけど、それがサステナビリティを考えるということなんだろう。

## 持続可能とは

WSGはウェブのためのサステナビリティだけど、どんな分野のサステナビリティを考えても、たぶんこの規模で考えることになるのだろう。これをきちんと議論して文書化しているW3Cは流石だと思う。そしてW3Cらしいな、とも思う。壮大だろうが、夢物語だろうが、考える価値があることは文書やガイドラインにしていく姿勢が、W3Cたらしめているんだろうな、と。

もうひとつ面白いと思ったのは、サービスの終わらせ方を計画することを要求していること。継続する意思がある段階でも、終了に備えておく。つまり終活だ。そういう意味では、いざ自身が終わっても、同様のサービスや製品に移行できるように競合含めたエコシステムの維持に貢献するという話にもつながる。利用者のことを考えるってこういうことなんだなぁ〜と関心すると共に襟元を正される。

持続可能とは、自分の持続だけではなく、自分が死んでもそれを未来に託すことも含めての持続可能ということらしい。

う〜ん、奥が深い。まだまだ自分のことがかわいいし、自分がどう楽しんでOSSを続けられるかばかり考えているので、自分が手を離した先のこと、自分が死んだ後のことも考えようよと言われても、すぐには切り替えられない。

ただ、まあ、もう「こういう考えがあるのか」と知ってしまったので、意識せずにはいられなくなってしまった。とりあえずできるところからやってみてもいいのだろうとは思う。

もちろん、盲目的にひとつの達成基準だけやっちゃおう〜みたいなのがダメっぽいことも、WSGを読む限りわかるので慎重にやりたいところであるのだけど。だからと言って、じゃあ完全シャットアウトするもの違うので、風邪引かない程度に無理せず考えていきたいなぁと思う。

最初の問い「継続していくこととはなんだろう？」の答えは見つからなかったけど、最初は自分のことだけを考えていたところから、急にずいぶんと高い俯瞰で、この問いを考え直せたので、収穫はあったはず。

サステナビリティはちょっと…と思った方も、今、考えていることを地球規模で考えてみると、面白いかもしれなよ。