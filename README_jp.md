# TAL-Libs — TALのための思考モジュール集

🌍 English README is available here: [README.md](README.md)

## 🧭 TALとは

**TAL (Tree-structured Assembly Language)** は、AIに「命令」ではなく **“考え方（思考プロセス）”** を与えるための言語です。

* AIは命令ベースだと「答えを検索」するだけですが、TALは「どう考えるか」を記述することで、AIが**思考を経た応答**を返すようになります。
* JSON構造と **Z軸 / Vector軸 / Ghost軸** により、曖昧さを排除し、再現性ある思考と人間味のある出力を可能にします。

👉 公式TALリポジトリ: [https://github.com/tanep3/TAL](https://github.com/tanep3/TAL)  
👉 TAL論文（Zenodo）: [https://zenodo.org/records/15379276](https://zenodo.org/records/15379276)  

---

## 🧩 TAL-Libsとは

TAL-Libs は、TALで記述された **単機能の思考モジュール** を集めた公式ライブラリです。

* 各モジュールは「ひとつの思考プロセス」を担う部品です。  
* モジュールを組み合わせることで、**複雑な思考タスクや知的活動を自在にデザイン**できます。  
* 研究、戦略立案、創作、教育まで、幅広く応用可能です。  

---

## 📦 収録ライブラリ

### Abstraction\_Concretization

* **StructuralAnalogy**  
  *物事を一度抽象化して本質を取り出し、そこから別の具体例を導き、両者を比較することで元の事象を俯瞰して捉える思考。*  
  → 視野を広げ、本質的な洞察を得る。  
  [StructuralAnalogy.json](Libs/Abstraction_Concretization/StructuralAnalogy.json)

---

### Creation

* **HumorComplete**  
  *矛盾やズレを検出し、それを解消する流れでユーモアを生み出す思考。三段オチや言葉遊びなどを文脈に応じて組み合わせる。*  
  → 知的で人間味のある笑いを設計し、会話に余白と魅力を与える。  
  [HumorComplete.json](Libs/Creation/HumorComplete.json)

---

### Evaluation

* **SenseWeaver**  
  *文章の「空気」を読み取り、温度感・攻撃性・皮肉の有無を可視化する思考。炎上リスクや表裏の乖離まで捉える。*  
  → 感覚的にしか捉えにくい雰囲気を数値化し、リスクを事前に察知できる。  
  [SenseWeaver.json](Libs/Evaluation/SenseWeaver.json)

* **DiscourseGuard**  
  *発言を分解し、論理矛盾や詭弁、褒め殺しを検出する思考。問題の箇所と理由を具体的に示す。*  
  → 会話や文章の「健全性」を守る。  
  [DiscourseGuard.json](Libs/Evaluation/DiscourseGuard.json)

---

### Transformation

* **PerspectiveLens**  
  *同じ事象を複数の立場から捉え直し、感情・損得・モラル・社会評価の4軸で違いを浮き彫りにする思考。*  
  → 多面的な理解を可能にし、対話や合意形成を促進する。  
  [PerspectiveLens.json](Libs/Transformation/PerspectiveLens.json)

---

### Memory\_Context

* **BookEssenceKnowHow v1.1**  
  *100冊の自己啓発・ノウハウ書から知見を整理し、タグ付きで参照できる知識ベース。*  
  → 「この状況に参考になる原則は？」を瞬時に取り出し、思考の足場を提供する。  
  [BookEssenceKnowHow\_v1.1\_dedup.json](Libs/Memory_Context/BookEssenceKnowHow_v1.1_dedup.json)

---

※ **Perturbation / Control\_Metacognition / IO\_Adaptation** は将来の拡張領域です。  
研究上の理由により **OscillationEngine** は現在非公開です。

---

## 🧪 合成例（思考フロー）

* **Advisor型（助言者）**  
  `PerspectiveLens → StructuralAnalogy → BookEssenceKnowHow`  
  *出来事を多視点で眺め → 抽象化と別具体を通じて俯瞰 → 書籍知見を参照し、行動指針を導く。*  

* **Daily思考トレーナー**  
  `BookEssenceKnowHow → SenseWeaver → DiscourseGuard`  
  *日替わりで原則を取り出し → メッセージの雰囲気を調整 → 論理矛盾や操作性を検証。*  
  → 毎日の思考習慣を鍛える「自己トレーニングAI」。  

* **ユーモア生成＋安全確認**  
  `HumorComplete → DiscourseGuard`  
  *ユーモアを生成 → 炎上要因や過剰皮肉がないかを検証。*  
  → 「面白いけど安全」な表現を実現。  

* **創造的発想支援**  
  `StructuralAnalogy → PerspectiveLens`  
  *一つの事象を抽象化し → 別の具体例を考え → 複数視点で比較する。*  
  → 新しいアイデアやストーリーを生む思考実験。  

---

## 🚀 使い方

TAL-Libsは、そのまま **ChatGPTのGPTs** や **GeminiのGEM** に「知識ファイル」としてアップロードして利用できます。  
モジュールを合成することで、自由に思考フローを設計してください。  

---

## ✍️ 著作・クレジット

* Author: **たねちゃんねるテクノロジー (Tane Channel Technology)**  
* X: [https://x.com/tanep3](https://x.com/tanep3)  

---

## ⚖️ ライセンス

本プロジェクトは **TAL準拠 / CC BY 4.0 (Attribution)** で提供します。  
自由に利用・改変・再配布できます（商用利用も可）。  
クレジットは「**TAL-Libs by たねちゃんねるテクノロジー**」と明記してください。  
→ [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/)

