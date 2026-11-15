# AcciLessNavi
**過去の交通事故データをもとに、「最短ルート」と「事故履歴を考慮した安全ルート」を並べて比較できる経路提案アプリです。**

[AcciLessNavi](https://tkb-api-320422667751.asia-northeast1.run.app)

![AcciLessNavi](./assets/AcciLessNavi_bordered.gif)

## 製品概要

### 背景（製品開発のきっかけ・課題等）

普段使っている地図アプリは「いちばん早く着く道」を案内してくれます。けれども、その道が過去に事故の多かった交差点や見通しの悪い道路を通っているかどうかは、通常の地図を見てもわかりません。

警察庁は、全国の交通事故の発生場所・日時・天候・死傷者数などを「交通事故統計オープンデータ」として公開しています。ところが、このデータは一般の利用者がそのまま日常のルート検索に使える形にはなっておらず、日々の経路選びには十分に活かされていません。

「数分の遠回りで事故の起きにくい道を通れるなら、そちらを選びたい」と考えたときに、自分の移動状況に合った判断材料を手軽に得られる手段をつくりたいと考え、本プロダクトを開発しました。

### 製品説明（具体的な製品の説明）

**AcciLessNavi** は、出発地と目的地を入力すると、最大3つのルート（最短・バランス・安全）を地図上に並べて表示・比較できるWebアプリケーションです。

- **最短ルート**：取得した経路候補のうち、所要時間がもっとも短いルート
- **バランスルート**：所要時間と事故リスクの中間にあるルート。条件を満たすときだけ表示されます。
- **安全ルート**：許容できる遠回りの時間内で、指定した移動条件における過去の事故リスク（重み）がもっとも小さいルート

使い方はシンプルな3ステップです。

1. **出発地と目的地を設定**：住所・駅名・施設名で検索するか、「現在地を使う」からGPSで出発地を設定します。
2. **移動条件を設定**：移動手段（徒歩・自転車・自動車）、出発日時、天気、時間帯、曜日区分を選びます。許容できる遠回りの時間は、最短ルートの所要時間に合わせて自動で決まります（最短時間の約3割、3〜30分）。0〜30分の範囲で手動でも指定できます。時間帯・曜日区分・天気は出発日時と地域から自動で設定され、手動で変更することも可能です。
3. **ルートを比較**：地図上のカードで、各ルートの所要時間・追加時間・過去の事故件数・推定リスクの減少率を見比べながら、納得して経路を選べます。

事故の重み（リスクスコア）は、移動手段・時間帯・曜日区分が一致する過去の事故を対象に、次のロジックで算出します。

- ルートが通る道路の区間・交差点に結び付けた事故をもとに、道路ごとに推定した事故リスクを合計する（どの道路の事故か判断できない事故は、ルートから約72m以内なら件数にだけ数える）
- 死者1人を負傷者10人分として換算し、事故の深刻度を重みに反映する
- 雨・霧・雪を指定した際は、同じ天候で起きた事故をさらに重く評価する（雨：2倍、霧・雪：4倍）

#### 実際の使用イメージ（柏駅から運河駅まで）


<p align="center">
 <img width="1137" height="1136" alt="スクリーンショット 2026-11-15 095404" src="https://github.com/user-attachments/assets/c3ae46e2-f2ec-4aed-a8e7-d0e73aa7c8c8" />
</p>
<p align="center">
  <strong>最短ルート</strong><br>
</p>

<br>
<p align="center">
<img width="1152" height="1127" alt="スクリーンショット 2026-11-15 095415" src="https://github.com/user-attachments/assets/80e0f902-74d8-419e-beca-0f6f401ade1c" />
</p>
<p align="center">
  <strong>バランス
ルート</strong><br>
</p>
<br>
<p align="center">
 <img width="1132" height="1082" alt="スクリーンショット 2026-11-15 095425" src="https://github.com/user-attachments/assets/ba763863-626a-4de0-85fc-b5bc9fd8af1b" />
</p>
<p align="center">
  <strong>安全なルート</strong><br>
</p>

#### デモ動画（柏駅から運河駅まで）



https://github.com/user-attachments/assets/9fa12b72-b40f-47f4-bb0c-326380478c1c


※今回は、ナビを実際に使用できてはいないため、模擬走行という形でナビの機能を紹介しています

### 特長

#### 1. 移動条件と「遠回りの許容時間」から最適な道を選べる

**過去の事故地点を一律に表示する既存の安全マップとは異なり、**「徒歩・自転車・自動車」や「天候・時間帯」といった利用者自身の移動状況に即した比較ができます。さらに「何分までなら遠回りできるか」を、最短ルートの所要時間から自動で決め（手動での指定も可能）、その範囲内で事故の重みが最小となるルートを提案します。

#### 2. 出発日時から時間帯・曜日・天気を自動で設定

時間帯は5区分（早朝・昼・夕・夜・深夜）、曜日区分は平日・休日（祝日・振替休日・年末年始を含む）で判定します。天気は Open-Meteo の現況・予報データから自動で取得します。将来の日時を指定すれば、事前の移動計画でも「その時刻・その天気」における事故傾向でルートを比較できます。自動設定された値は、いつでも手動で変更可能です。

#### 3. 現在地からのGPSナビゲーション

選択したルート上で、現在地の追従・残り距離と所要時間の表示・事故多発区間への接近通知を行うナビ機能を搭載しています。実機のGPSとデモ用の模擬走行は共通の判定エンジンで動作し、往復や折り返しのような複雑な経路でも誤った位置を確定しないようにしています。

### 解決できること

- 経路を選ぶ際に「速さ」だけでなく、過去の事故履歴という客観的なデータを判断材料として手軽に活用できます。
- 通勤・通学や初めて訪れる土地での移動前に、ルート周辺で過去にどのような事故が発生していたかを把握し、遠回りの時間的負担と比較しながら納得して道を選べます。
- 徒歩・自転車・自動車など、移動手段によって異なる事故の発生傾向や注意すべき箇所を比較・把握できます。

### 今後の展望

- 実データおよび外部サービスを接続した本番環境へのデプロイ（Cloud Run＋IAP)
- 事故の重み付けパラメータを、より多くの経路・年度データで検証し精緻化する。
- 交通量や歩行者数などのデータを掛け合わせ、事故件数だけに依存しない評価指標を検討する.

### 注力したこと（こだわり等）

- **仕様とスキーマを先に固め、テストで守る開発**：OpenAPI 3.1から型と検証スキーマを自動生成しています。バックエンドとフロントエンドが同一の応答例を通過することをテストで検証しています。
- **検索条件を自動設定しつつ手動で上書きできる** 出発日時から時間帯と天候を自動で設定するので、利用者は条件を選ばなくても検索できます。手動で選んだ条件は自動取得で上書きされず、出発日時を変えたときだけ自動設定に戻ります。

## 開発技術
### 活用した技術
#### API・データ
* [警察庁 交通事故統計オープンデータ](https://www.npa.go.jp/publications/statistics/koutsuu/opendata/index_opendata.html)（本票 2019〜2025年、約218万件）と、内閣府「国民の祝日」CSV
* OSRM：旧方式（schema 2）の経路候補の取得。現行の新方式（schema 3）はrelease同梱の道路グラフ上で自前に探索し、OSRMを呼びません。`OSRM_*_BASE_URL` と `ROUTING_ATTRIBUTION` は起動時に必須ですが、新方式の経路探索では呼ばれません（`ROUTING_ATTRIBUTION` は応答に使われません）。
* Geoapify Geocoding API：住所検索
* Open-Meteo：出発日時・地点の天気予報
* OpenFreeMap：地図タイル
* ブラウザの API：Geolocation、Web Speech、Screen Wake Lock、Service Worker

#### フレームワーク・ライブラリ・モジュール
* フロントエンド：React、TypeScript、Vite、openapi-typescript
* バックエンド：Rust、Axum
* 基盤：Docker、GitHub Actions

#### デバイス
* スマートフォン
* PC のブラウザ

### 独自技術
#### ハッカソンで開発した独自機能・技術
* **事故リスクで経路を比べる計算エンジン**：新方式（schema 3）では、事故を道路の区間・交差点へ割り当て、移動手段・時間帯・曜日区分で絞り込み、天候も重みに反映した推定リスクで候補を比べます。そのうえで「遠回りの許容時間」の範囲で最も安全な経路を選びます。詳しい条件と計算は [behavior.md](docs/api/behavior.md) を参照してください。旧方式（schema 2）のOSRM候補と距離のガウス重みは、behavior.md の付録Aに残しています。
  [`backend/src/domain/`](backend/src/domain/)、[`docs/route-scoring-decision.md`](docs/route-scoring-decision.md)、commit [`5e72f0b`](https://github.com/jphacks/tkb_2612/commit/5e72f0b)
* **往復・重複区間に強い GPS の照合**：経路が往復したり重なったりする区間でも、進行方向の複数の仮説を並行して追い、取り違えずに現在地を経路に合わせます。実機 GPS と模擬走行が同じ判定器を通ります。
  [`frontend/src/navigation/matcher.ts`](frontend/src/navigation/matcher.ts)、commit [`87bbbc7`](https://github.com/jphacks/tkb_2612/commit/87bbbc7)
* **危険区間への接近通知と模擬走行**：移動手段ごとの距離（徒歩80m・自転車150m・自動車300m）で接近を判定し、地図上の表示と音声で知らせます。運転中に操作を求めない受動的な表示です。デモ用のビルドでは、経路の上を走る模擬走行で動作を確認できます。
  [`frontend/src/navigation/alerts.ts`](frontend/src/navigation/alerts.ts)、commit [`a94e4bb`](https://github.com/jphacks/tkb_2612/commit/a94e4bb)、PR [#20](https://github.com/jphacks/tkb_2612/pull/20)（[`d8fc96b`](https://github.com/jphacks/tkb_2612/commit/d8fc96b)）

## 動かし方

### Dockerで起動してlocalhostで確認する

APIサーバ・フロントエンド・事故データを1つのイメージに入れ、手元の `http://localhost:8080/` で確認します。経路はサーバ内の道路グラフで計算します。住所検索と天気は外部のサービス（Geoapify・Open-Meteo）に接続します。OSRMのURL設定は起動検査のために必要ですが、新方式の経路探索では呼びません。

必要なもの：Docker、Rust 1.88以上（事故データの前処理に使用）、日本全国のOpenStreetMapデータ（PBF。道路グラフの作成に使用）、[Geoapify](https://www.geoapify.com/) のAPIキー（住所検索に使用）。

1. 事故データの前処理を行い、releaseを作ります。まず `prepare_release` で schema 2 のbase releaseを作ります。続いて `routing_prep` の `osm-graph`→`restrictions`→`topology`→`accident-attrs`→`accident-snap`→`risk-fit`→`od-index`→`alt`→`package` を実行し、schema 3 のrelease（11ファイル）を作ります。`package` の `--base-release` にはbase releaseを、`--output` には `backend/data` を渡します。`package` が標準出力に出す `release_id` を控え、次の手順の `$RELEASE_ID` に使ってください。各サブコマンドの引数は `backend/src/bin/routing_prep.rs` の説明に従います。

   ```bash
   cargo run --release --manifest-path backend/Cargo.toml --bin prepare_release -- \
       --accident-dir accident --holidays accident/syukujitsu.csv --output backend/data
   # 続いて routing_prep の osm-graph → restrictions → topology → accident-attrs →
   # accident-snap → risk-fit → od-index → alt → package を実行する。
   # package が標準出力に出すJSONの release_id を RELEASE_ID に設定する
   ```

2. イメージをビルドします。実際に移動しなくてもナビを試せる模擬走行は既定で含まれます（外すときは `--build-arg VITE_ENABLE_SIMULATION=false`）。

   ```bash
   docker build \
     --build-arg ACCIDENT_RELEASE=backend/data/releases/$RELEASE_ID \
     --build-arg VITE_MAP_STYLE_URL=https://tiles.openfreemap.org/styles/liberty \
     --build-arg VITE_ROUTING_ATTRIBUTION="© OpenStreetMap contributors" \
     --build-arg VITE_MAP_ATTRIBUTION="OpenFreeMap © OpenMapTiles Data from OpenStreetMap" \
     -t acciless-navi:local .
   ```

3. Geoapifyのキーをファイルに保存し、接続先を書いた環境変数ファイルを作ります。キーはリポジトリの外に置いてください。

   ```bash
   printf %s 'GeoapifyのAPIキー' > ~/geoapify.key
   chmod 600 ~/geoapify.key
   cat > ~/acciless.env <<'EOF'
   PORT=8080
   UPSTREAM_GATE=local
   OSRM_WALK_BASE_URL=https://routing.openstreetmap.de/routed-foot/
   OSRM_BIKE_BASE_URL=https://routing.openstreetmap.de/routed-bike/
   OSRM_CAR_BASE_URL=https://routing.openstreetmap.de/routed-car/
   GEOAPIFY_BASE_URL=https://api.geoapify.com/
   GEOAPIFY_API_KEY_FILE=/secrets/geoapify/key
   OPEN_METEO_BASE_URL=https://api.open-meteo.com/
   EXTERNAL_USER_AGENT=acciless-navi-local/0.1 (+https://github.com/jphacks/tkb_2612)
   ROUTING_ATTRIBUTION=© OpenStreetMap contributors
   GEOCODING_ATTRIBUTION=[{"text":"Powered by Geoapify","url":"https://www.geoapify.com/"}]
   EOF
   ```

   `OSRM_*_BASE_URL` と `ROUTING_ATTRIBUTION` は起動時の設定検査で必須のため書いておきますが、現行の新方式（schema 3）の経路探索ではOSRMに接続せず、`ROUTING_ATTRIBUTION` も応答に使いません。

4. コンテナを起動します。キーのファイルを読めるように、自分のユーザーIDで実行します。

   ```bash
   docker run -d --name acciless-navi --user "$(id -u):$(id -g)" \
     -p 127.0.0.1:8080:8080 --env-file ~/acciless.env \
     -v ~/geoapify.key:/secrets/geoapify/key:ro \
     acciless-navi:local
   curl -s http://127.0.0.1:8080/api/health
   ```

   事故データの読み込み中は `/api/health` が503を返します。`"status":"ok"` になったら、ブラウザで `http://localhost:8080/` を開きます。

5. 止めるときは `docker rm -f acciless-navi` を実行します。
