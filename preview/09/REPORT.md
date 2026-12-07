# V0.1.0 観戦アプリ統合試作 / PREVIEW 09

状態: 試験公開・統括による開発検査済み。正式受入・独立QAではない。
公開先: https://sudouhu.github.io/hgw-viewer/preview/09/

## 成果
- 7陣営、5日間の戦争、開戦前と終戦を含む12時間帯、44場面、68固定ダイス、11確定イベント、79再生単位。
- ダイスの重要度、全選択肢・出目・確率、日程/陣営/戦線選択、未観戦のまま進行、過去の再訪を維持。
- 攻撃、スキル、宝具、令呪、回復、強化、弱体、回避、防御、HP0、固有復活、消滅、監督役告知、終戦表示。専用の固有宝具素材ではなく共通演出。
- 本体・凍結仕様・既存プレビューは変更していない。公開mainはpreview/09の3ファイルだけ追加。

## 検査・再現
開発ブランチで Node.js により `node preview/09/checks.js` を実行する。依存パッケージなし。
このセッションはGitHub取得内容をJavaScript実行環境に渡して同一テスト関数を実行した。
- modelAssertions: 473（ID照合含む）
- mockDOMAssertions: 643（全79再生単位、全日程移行、読み飛ばし、再訪、保存復元、固定出目、選択強調、模擬タイマー、演出発動）
- invalidFixturesRejected: 19（上記473に含む）
- finalAlive: 1
- main/developのindex.html, replay-model.js, replay.jsonが3/3一致
- GitHub Pages直接接続: DNS制限で未確認、公開URLのweb確認も不可。
- 実ブラウザ、iPhone、JSON選択、CSS寸法/演出の実視認は未実施。模擬DOMはブラウザの代替認定ではない。

## 暫定データ契約
schema_version: 0.3-preview。7クラスのidとHP/MP上限を定義。scenesはday/phase順、観戦unitごとに独立した変更対象。phaseはopening/day/night/ending。夜のfrontは2チーム、同時間帯の同一陣営重複は拒否。各stepはactor/title/question/pre/after/changes/effect/importance、ダイスはoptions（正整数配分合計100）とroll（1..100）、確定イベントはevent:trueでroll/optionsを持たない。battleはround/distance/advantage（左側基準）を持ち、判定後に表示。状態パッチはhp/mp/seals/status/関係/強化/弱体等。固有復活と消滅はHP0から、令呪消費は1画、HP0令呪回復は禁止。complete:trueでは最終生存1陣営とwinner/終戦イベントの一致を要求。実際の効果・判定は固定データが出所であり、viewerは戦闘裁定や再抽選を行わない。
観戦履歴と世界状態は独立。未観戦の過去は世界状態に反映、現在観戦中の陣営に必要な状態は表示する。別戦線の未観戦詳細は伏せる。脱落の公式表示は前時間帯までの監督役告知に基づく。全データがクライアントに配布されるため、開発者ツール等からの閲覧防止は対象外。正式エンジンの観測権限とは未照合。

## 再開優先順位
1. 実iPhoneで日程操作、戦闘画面の高さ、演出、途中再開、終戦まで確認。
2. 実ブラウザの自動操作試験とJSON読込。再現不具合は限定修正。
3. 正式エンジンとの変換契約・能力裁定・観測権限の照合。試作データを正式試験証拠に転用しない。
4. 固有宝具/クラス演出、長期リプレイの性能評価。
未完了作業を合格扱いしない。ユーザー承認はV0.0.9の観戦方向性まで。V0.1.0正式承認未取得。
