---
theme: default
title: Cloudflare Stack から学ぶ エッジコンピューティングにおける分散SQLite
titleTemplate: "%s"
info: |
  ## Cloudflare Stack から学ぶ エッジコンピューティングにおける分散SQLite
  Edge Compute / Distributed SQLite / DBアーキテクチャの変化
drawings:
  persist: false
transition: slide-left
---
---
layout: cover
class: text-center
---
# Cloudflare Stack から学ぶ
## エッジコンピューティングにおける分散SQLite

Edge Compute • Distributed SQLite • DBアーキテクチャの変化

Cloudflare Workers / Cloudflare D1 / Turso

---
layout: two-cols
class: gap-8
---
# この発表のきっかけ

<div class="flex flex-col justify-center">

最近この本を読みました

<div class="mt-6 text-2xl font-semibold text-white">
  「Web開発者のための［入門］Cloudflare Workers」
</div>

<br><br>
<div class="mt-4 text-sm text-gray-600">
  Hono触っててなんとなくAPIデプロイできてるけど、 Cloudflare のこと全然わかってないなと思ってポチりました
</div>

</div>

::right::

<div class="flex flex-col items-center justify-center h-[480px]">
  <img
    src="https://gihyo.jp/assets/images/cover/2026/9784297154387.jpg"
    alt="Web開発者のための［入門］Cloudflare Workers 表紙"
    class="h-full w-auto rounded-lg shadow-lg object-contain"
  />
</div>

---
layout: two-cols
class: gap-8
---
# Cloudflare Workers

<div class="space-y-4">

### 特徴

FaaS(Function as a Service) <br>
AWS LambdaやGoogle Cloud Functionsとは違い<span class="text-red-500">エッジ戦略</span>を取っている

- **CDNのサーバー拠点(POP)でコード実行** 
  - ユーザーに最も近いエッジで処理することができる
- **V8 isolate** 
  - 軽量・高速な実行(JSあるいはWASMで実行可能)
- **低レイテンシ (0ms Cold Start)** 
  - 地理的に近いため応答が速い

</div>

::right::

<div class="flex flex-col justify-center h-full pl-8 border-l-2 border-indigo-200">

### 構造

<div class="flow-box my-4">
  User(Tokyo)<br>
  <span class="text-indigo-500">↓</span><br>
  Tokyo Edge Worker<br>
  <span class="text-indigo-500">↓</span><br>
  API処理
</div>

<div class="text-sm text-gray-600 mt-2">
  従来のサーバーレスと違い、CDNのエッジノードで直接コードが実行される
</div>

</div>

---

# Edge Computeの課題

## Workersは速いが... **DBへのアクセスが遠いんじゃ**

<div class="grid grid-cols-2 gap-8 mt-8">

<div>

### 問題点

| 課題                   | 説明                            |
| ---------------------- | ------------------------------- |
| **レイテンシ**         | エッジ→中央DBの往復で遅延が発生 |
| **接続問題**           | 長距離接続・コールドスタート    |
| **serverlessとの相性** | コネクションプールが使いにくい  |

</div>

<div>

### 例

<div class="flow-box text-left text-sm">
  User(Tokyo)<br>
  <span class="text-indigo-500">↓</span><br>
  Tokyo Edge Worker（低レイテンシ）<br>
  <span class="text-red-500">↓ 遠いし、コネクションプール使えないから接続大変！</span><br>
  US Database (DBサーバー)
</div>

<br><br>
Cloudflareはこれを解決すべく、<span class="text-indigo-500">Hyperdrive</span>というエッジ用のコネクションプールを提供するサービスがあるが、それでも制約は多い...


</div>



</div>

---
layout: two-cols
class: gap-8
---
# Edge Databaseの登場

<div class="space-y-4">

エッジでDBも完結させる動きが始まった。

<br>

そして、エッジDBにSQLiteを採用したサービスが登場。

<br>

### ・Cloudflare D1 

Workers と統合された SQLite

<br>

### ・Turso

libSQL ベースのエッジ分散DB

</div>



::right::

<div class="flex flex-col justify-center h-full pl-8 border-l-2 border-green-200">

### 構造の変化

<div class="flow-box my-4 text-sm">
  <span class="text-gray-500">従来:</span> Worker → Central DB（遠い）<br><br>
  <span class="text-green-600 font-semibold">現在:</span> Worker<br>
  <span class="text-green-500">↓</span><br>
  Edge Database（同じエッジで完結）
</div>

### メリット

- ✅ **低レイテンシ** — DBもエッジに
- ✅ **SQL利用可能** — 既存の知識が活きる
- ✅ **エッジで完結** — 処理が一箇所に集約

</div>

---
layout: two-cols
class: gap-8
---
# SQLiteの特徴おさらい

<div class="space-y-4">

SQLiteってモバイル開発のローカルストレージとして使ってなかったけ？

<br><br>

### なぜSQLiteを選ぶのか？

- **サーバ不要** — 組み込み型DB
- **単一ファイル** — シンプルな運用
- **非常に高速** — オーバーヘッドが小さい
- **世界で最も使われているDB** — 組み込み・モバイルで圧倒的シェア




</div>

::right::

<div class="flex flex-col justify-center h-full pl-8 border-l-2 border-amber-200">

### 構造

<div class="flow-box my-4">
  App<br>
  <span class="text-indigo-500">↓</span><br>
  SQLite library<br>
  <span class="text-indigo-500">↓</span><br>
  DB file（.db / .sqlite）
</div>

<div class="text-sm text-amber-700 mt-2 bg-amber-50 px-3 py-2 rounded-lg">
  エッジ環境では「サーバレス」が大きなメリット
</div>

</div>

---

# SQLiteの開発体制

## SQLiteは少し特殊

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

- **OSS** だが、**外部コントリビューションをほぼ受けない**
- SQLite core team による厳格な開発

### 特徴

| メリット       | トレードオフ         |
| -------------- | -------------------- |
| 非常に安定     | 大きな機能追加は慎重 |
| 後方互換を重視 | 新機能の採用が遅い   |

</div>

<div>

### 追加されにくいもの

<div class="space-y-2 mt-4">
  <div class="slide-card">replication（レプリケーション）</div>
  <div class="slide-card">networking（ネットワーク機能）</div>
  <div class="slide-card">cloud features（クラウド向け機能）</div>
</div>

<div class="mt-6 text-sm text-red-600 bg-red-50 px-4 py-2 rounded-lg">
  → 分散・エッジ向けのニーズに応えきれない
</div>

</div>

</div>

---
layout: center
class: text-center
---
<div class="space-y-6">

# libSQL

<div class="text-2xl text-gray-600">
  2023年
</div>

<div class="text-xl leading-relaxed">
  <strong class="text-indigo-600">Turso</strong> は SQLite を fork<br>
  それが <strong class="text-indigo-600">libSQL</strong>
</div>

<div class="mt-12 p-6 bg-indigo-50 rounded-xl border-2 border-indigo-200 inline-block">
  <div class="text-lg font-semibold text-indigo-800">
    目的：SQLiteをクラウドDBへ進化
  </div>
</div>

</div>

---

# libSQLで追加された機能

## SQLite + Distributed System

<div class="mt-6">

| 機能                 | 説明                             |
| -------------------- | -------------------------------- |
| **replication**      | leader-follower 構成             |
| **HTTP protocol**    | HTTP経由で接続                   |
| **WebSocket**        | Edge接続に最適                   |
| **embedded replica** | ローカルレプリカで超低レイテンシ |
| **WASM support**     | ブラウザ内でDB実行も可能         |

</div>

<div class="mt-10 flex justify-center gap-4 items-center">
  <span class="px-4 py-2 bg-indigo-500 rounded-lg font-semibold">SQLite の良さ</span>
  <span class="text-2xl text-indigo-500">+</span>
  <span class="px-4 py-2 bg-indigo-500 rounded-lg font-semibold">分散システムの機能</span>
</div>

---
layout: two-cols
class: gap-8
---
# Turso

<div class="space-y-4">

### libSQLのクラウド版

<div class="mt-8 p-4 bg-indigo-500 text-white rounded-lg text-sm">
  libSQL をマネージドサービスとして提供している
</div>

### 構造

<div class="flow-box my-4">
  App<br>
  <span class="text-indigo-500">↓ HTTP</span><br>
  Turso<br>
  <span class="text-indigo-500">↓</span><br>
  libSQL cluster
</div>

</div>

::right::

<div class="flex flex-col justify-center h-full pl-8 border-l-2 border-indigo-200">

### 特徴

- **世界中にDB配置** — マルチリージョン
- **Edge replica** — エッジにレプリカを配置
- **serverless friendly** — HTTP接続でコネクション問題を解消



</div>

---

# Central DB vs Edge DB の構図

<div class="mt-8 flex justify-center gap-16">

<div class="text-center flex-1 max-w-xs">
  <div class="vs-badge left mb-4">Postgres world</div>
  <div class="space-y-2 text-left">
    <div class="slide-card">Supabase</div>
    <div class="slide-card">Neon</div>
  </div>
</div>

<div class="flex flex-col justify-center text-3xl font-bold text-gray-400">
  vs
</div>

<div class="text-center flex-1 max-w-xs">
  <div class="vs-badge right mb-4">Distributed SQLite world</div>
  <div class="space-y-2 text-left">
    <div class="slide-card">Cloudflare D1</div>
    <div class="slide-card">Turso</div>
  </div>
</div>

</div>

<div class="mt-12 text-center">
  <div class="text-xl font-semibold text-gray-600">
    Central DB vs Edge DB
  </div>
  <div class="mt-4 text-sm text-gray-500">
    エッジコンピューティングの普及とともに、DBの新たなあり方が生まれた
  </div>
</div>

---

# 分散SQLiteって実はAIエージェント開発と相性が良い

<div class="grid grid-cols-2 gap-6 mt-6">

<div>

### AIエージェントの長期メモリ

短期メモリ + **長期メモリ** を持つ

- 会話履歴・ユーザー設定
- タスク履歴・知識メモ

### 課題：エージェントは大量に生成される

1つのアプリケーション内でも、ユーザーごと・セッションごと・タスクごとに、多数のAIエージェントインスタンスが立ち上がる

ex: agent-1, agent-2, ... agent-1000

それぞれが **memory DB** を持つ

</div>

<div>

### SQLite が向く理由

- 小さなDBを**大量に**持てる
- 軽量・ローカルで高速

### Distributed SQLite（例：Turso）

<div class="flow-box text-sm my-3">
  Agent<br>
  <span class="text-indigo-500">↓</span><br>
  local SQLite replica<br>
  <span class="text-indigo-500">↓ sync</span><br>
  global DB
</div>

- 低レイテンシ・グローバル同期
- **1エージェント1DB** の時代に相性◎

</div>

</div>

<div class="mt-8 p-4 bg-indigo-50 rounded-xl border-2 border-indigo-200 text-center">
  <span class="text-lg font-semibold text-indigo-800">「1アプリ1DB」ではなく「1エージェント1DB」</span><br>
  <span class="text-gray-600">SQLite + Distributed replication が非常に相性が良い</span>
</div>

---
layout: center
class: text-center
---
<div class="space-y-8">

# まとめ


<div class="text-lg">
  AIエージェント時代、分散SQLite注目してみても良いかも 🚀
</div>

<div class="pt-8 text-sm text-gray-500">
  ご清聴ありがとうございました
</div>

</div>
