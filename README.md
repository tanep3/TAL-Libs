# TAL-Libs — Thinking Modules for TAL

## 🧭 What is TAL

🇯🇵 日本語版READMEはこちら: [README_jp.md](README_jp.md)

**TAL (Tree-structured Assembly Language)** is a language designed to give AI not just *commands*, but **ways of thinking (cognitive processes)**.

* With command-based prompts, AI tends to *retrieve answers* like a dictionary.
* With TAL, AI learns *how to think*, and returns responses that go through reasoning and reflection.
* By combining **JSON structure, Z-axis, Vector-axis, and Ghost-axis**, TAL eliminates ambiguity, ensures reproducibility, and adds human-like qualities to AI output.

👉 Official TAL Repository: [https://github.com/tanep3/TAL](https://github.com/tanep3/TAL)  
👉 TAL Paper (Zenodo): [https://zenodo.org/records/15379276](https://zenodo.org/records/15379276)

---

## 🧩 What is TAL-Libs

TAL-Libs is the official collection of **single-function thinking modules** written in TAL.  

* Each module represents one *specific cognitive process*.  
* By combining them, you can **design complex reasoning tasks** as if you were assembling with building blocks.  
* Applications range from research and strategy design to creativity and education.  

---

## 📦 Included Libraries

### Abstraction\_Concretization

* **StructuralAnalogy**  
  *Abstract a phenomenon to capture its essence, then generate another concrete example, and compare both to gain a bird’s-eye understanding of the original.*  
  → Reveals hidden structures and provides new insights.  
  [StructuralAnalogy.json](Libs/Abstraction_Concretization/StructuralAnalogy.json)  

---

### Creation

* **HumorComplete**  
  *Detects inconsistencies or mismatches and resolves them in a humorous way. Integrates multiple humor patterns (three-step punchline, wordplay, irony) depending on context.*  
  → Creates intelligent, context-sensitive humor that adds humanity and impact.  
  [HumorComplete.json](Libs/Creation/HumorComplete.json)  

---

### Evaluation

* **SenseWeaver**  
  *Reads the “atmosphere” of text: warmth, aggressiveness, irony, or hidden sarcasm. Detects divergence between tone and content, and flags potential risks.*  
  → Makes the invisible “vibe” of a message visible, enabling anticipation of risks.  
  [SenseWeaver.json](Libs/Evaluation/SenseWeaver.json)  

* **DiscourseGuard**  
  *Breaks down statements to identify logical contradictions, sophistry, or manipulative praise. Points out where the problem lies and why.*  
  → Protects the *soundness* of conversations and arguments.  
  [DiscourseGuard.json](Libs/Evaluation/DiscourseGuard.json)  

---

### Transformation

* **PerspectiveLens**  
  *Reinterprets the same event from multiple stakeholder views, highlighting differences across four axes: emotion, interest, morality, and social evaluation.*  
  → Encourages multi-perspective understanding and consensus building.  
  [PerspectiveLens.json](Libs/Transformation/PerspectiveLens.json)  

---

### Memory\_Context

* **BookEssenceKnowHow v1.1**  
  *A curated knowledge base of 100 self-development and know-how books, indexed by title, author, and custom domain tags.*  
  → Provides quick references to guiding principles and serves as a mental trigger for ideation.  
  [BookEssenceKnowHow\_v1.1\_dedup.json](Libs/Memory_Context/BookEssenceKnowHow_v1.1_dedup.json)  

---

※ **Perturbation / Control\_Metacognition / IO\_Adaptation** are reserved for future expansion.  
For research reasons, **OscillationEngine** is currently not public.  

---

## 🧪 Examples of Composition (Thinking Flows)

* **Advisor type**  
  `PerspectiveLens → StructuralAnalogy → BookEssenceKnowHow`  
  *View an event from multiple perspectives → abstract and analogize → reference principles from books to propose action guidelines.*  

* **Daily Thinking Trainer**  
  `BookEssenceKnowHow → SenseWeaver → DiscourseGuard`  
  *Retrieve a principle daily → adjust its tone and atmosphere → validate against contradictions or manipulations.*  
  → Works as a “self-training AI” for everyday reflection.  

* **Humor with Safety**  
  `HumorComplete → DiscourseGuard`  
  *Generate humor → check for risks such as offensive sarcasm or inappropriate irony.*  
  → Ensures humor is “funny yet safe.”  

* **Creative Idea Generation**  
  `StructuralAnalogy → PerspectiveLens`  
  *Abstract one phenomenon → generate another concrete case → compare them through multi-stakeholder perspectives.*  
  → Sparks novel insights and narrative creation.  

---

## 🚀 How to Use

TAL-Libs modules can be directly uploaded as **Knowledge Files** to **ChatGPT GPTs** or **Gemini GEMs**.  

* Import the JSON files from this repository.  
* Define which modules to use and how to chain them.  
* Example: *“Use PerspectiveLens to map 4 axes → StructuralAnalogy for abstraction → BookEssence to ground with principles.”*  

---

## ✍️ Credits

* Author: **Tane Channel Technology**  
* X: [https://x.com/tanep3](https://x.com/tanep3)  

---

## ⚖️ License

This project is provided under the **TAL License Scheme / CC BY 4.0 (Attribution)**.  
You are free to use, modify, and redistribute (including commercial use), **with attribution** to “**TAL-Libs by Tane Channel Technology**”.  
→ [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/)  

