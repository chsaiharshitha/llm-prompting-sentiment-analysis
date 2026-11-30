# Prompt Engineering & Sentiment Interpretation Across Text Genres

> **A comparative NLP analysis evaluating how reasoning techniques, system roles, and temperature settings influence Large Language Model (LLM) sentiment interpretation across contrasting literary, personal, and scientific texts.**

*Developed by Chidagani Sai Harshitha — MSc Information Systems, University College Dublin (IS41720).*

---

## 📌 Overview

Sentiment analysis becomes deeply nuanced when texts involve metaphor, layered emotion, or mixed registers. This project investigates how prompt design controls the **tone, structure, interpretability, and precision** of LLM sentiment analysis across three distinct genres dealing with grief, mortality, and emotional struggle:

1. **Poetry:** *"No Man is an Island"* by John Donne (1624) — Metaphorical and philosophical reflection on human interconnectedness and mortality.
2. **Personal Correspondence:** *Vincent van Gogh’s Final Letter to Theo* (July 1890) — Intimate, emotionally conflicted reflection on artistic sacrifice, despair, and devotion.
3. **Science / Health Communication:** *"How to Ease Grief and Loss During the Holidays and Help Your Brain Heal"* (NPR, Doucleff 2021) — Dual-register article blending lived grief narratives with neurobiology.

---

## 🧪 Experimental Design

Experiments were conducted in the **IS41720 Hugging Face Space** environment. Six controlled runs ($3 \text{ texts} \times 2 \text{ strategies}$) isolated variables across **reasoning style**, **system role**, and **temperature**:

| Document | Content Type | Strategy 1 | Temp | Strategy 2 | Temp |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **John Donne Poem** | Open-Source Literature | Direct (No Technique) | `1.0` | Chain-of-Thought (CoT) | `0.5` |
| **Van Gogh Letter** | Personal Correspondence | Role: *Creative Assistant* | `0.6` | Role: *Technical Analyst* | `0.3` |
| **NPR Grief Blog** | Science / Health Article | *Creative Assistant* + CoT | `1.0` | *Technical Analyst* + CoT | `0.5` |

### Qualitative Evaluation Dimensions
Outputs were evaluated across five criteria:
* **Polarity & Nuance:** Detection of mixed, ambivalent, or layered emotional tones.
* **Faithfulness:** Accuracy to the source text without hallucinated claims.
* **Structure & Clarity:** Transparency and logical traceability of the reasoning chain.
* **Coverage:** Inclusion of key textual cues, metaphors, and themes.
* **Genre Alignment:** Appropriateness of analytical register relative to the original text type.

---

## 📊 Key Findings

1. **Chain-of-Thought (CoT) Enhances Transparency & Ambivalence Detection:**  
   On Donne's poem, Direct prompting (`T=1.0`) produced a fluent, lyrical summary but hid its reasoning steps. CoT (`T=0.5`) decomposed positive, neutral, and negative elements explicitly, clearly surfacing the tension between human solidarity and mortality.
2. **Role Conditioning Steers Interpretive Lens Without Losing Nuance:**  
   On Van Gogh's letter, *Creative Assistant* (`T=0.6`) produced an empathetic, narrative reading of his artistic sacrifice, while *Technical Analyst* (`T=0.3`) systematically categorized positive, neutral, and negative affective states—preserving emotional sensitivity even at low temperature.
3. **Combining Role + CoT Excels on Multi-Register Texts:**  
   On the NPR grief article, pairing roles with CoT prevented the model from collapsing emotional and scientific content into a single flat label: *Creative + CoT* (`T=1.0`) wove empathy with neuroscience, whereas *Technical + CoT* (`T=0.5`) cleanly separated phenomenological grief from neurobiological study limitations.
4. **Genre-Matched Temperature Controls the Creativity–Precision Trade-off:**  
   Lower temperatures (`0.3–0.5`) yielded structured, reproducible outputs suited for research and annotation, while higher temperatures (`0.6–1.0`) produced warmer, human-centered prose better aligned with personal and literary texts.

---

## 💡 Practical Prompting Guidelines

| Use Case / Text Type | Recommended Prompt Strategy | Temperature |
| :--- | :--- | :---: |
| **Research, Annotation & Moderation** | *Technical Analyst* + Chain-of-Thought | `0.3 – 0.5` |
| **Human-Readable & Empathetic Summaries** | *Creative Assistant* (with optional CoT) | `0.6 – 1.0` |
| **Ambiguous / Metaphorical Literature** | Chain-of-Thought (neutral or dual-role) | `0.4 – 0.6` |
| **Mixed Emotional & Scientific Content** | Run *Creative + CoT* and *Technical + CoT* in parallel | `0.5` / `1.0` |

---

## 📂 Repository Contents

* `25205873_LMM Report_Assignment-1.docx` — Full task analysis report covering methodology, comparative evaluation, temperature/role discussion, and practical prompting guidelines.
* `25205873_LMM Assignment-1_Experiment Output.docx` — Complete raw model outputs generated across all six experimental runs on Hugging Face Space.

---

## 👤 Author

**Chidagani Sai Harshitha**  
MSc Information Systems, University College Dublin — `sai.chidagani@ucdconnect.ie`
```[cite: 51, 52]
