
# LLM Related: Full-Stack LLM Algorithms & Implementation Log

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C)](https://pytorch.org/)
[![Status](https://img.shields.io/badge/Status-Active_Learning-green)]()

> **"What I cannot create, I do not understand."** — *Richard Feynman*

---

## 💭 My Insights & Thoughts

*A few words from the heart before we dive in:*

Working in the LLM field can sometimes be incredibly anxiety-inducing. The technology moves too fast. Today you're studying PPO, and tomorrow DeepSeek releases GRPO. However, I've found that **"coding from scratch" is the best cure for technical anxiety.**

Here are a few takeaways from building this repository:

1.  **Don't blindly trust frameworks; read the source code.** I used to think PPO was just a few lines of `import`. But when I wrote `ppo_from_scratch` line by line, I finally understood what an "Advantage Function" or "Policy Clipping" really meant. The satisfaction of that code running is worth more than debugging 10 different APIs.
2.  **DeepSeek is truly impressive.** While reproducing `grpo_from_scratch` and `deepseek_learn`, I realized how brilliant it was to remove the Critic model and switch to Group Relative Policy. It’s not just about saving VRAM; it’s a paradigm shift in logic.
3.  **The "dirty work" is the real moat.** Everyone talks about algorithms, but when building RAG, I realized the hardest part isn't the retrieval—it's **how to accurately extract tables from a PDF**. That's why you'll see `table_extract` and `pdf2markdown` here. These unglamorous data-cleaning tools are often more valuable in production than a fancy model.
4.  **Demystification.** Once you've hand-rolled a MoE (Mixture of Experts) Router or written a simple Agent loop, the "magic" fades. You realize LLMs aren't sorcery; they are math and engineering, and they can be mastered.


---

## 📂 Directory Structure

Here's a quick breakdown of this repository: it's basically a one-stop shop for everything LLM related. We're talking the full stack here, covering the nitty-gritty of low-level training all the way up to high-level applications you can actually use. All these resources were gathered from open-source materials found online—long live open source.

### 1. 🔥 Core Training & RLHF (Alignment)
*The most hardcore and cutting-edge section, focusing on making models "smarter".*

*   **`grpo_from_scratch`** 
    *   **What is it**: A reproduction of the GRPO (Group Relative Policy Optimization) algorithm behind **DeepSeek-R1**.
    *   **Highlights**: Removes the Critic model for higher training efficiency. If you want to understand why DeepSeek is so strong, start here.
*   **`ppo_from_scratch`**
    *   **What is it**: Implementation of the classic PPO algorithm (used by ChatGPT).
    *   **Highlights**: The cornerstone of RLHF. If you don't understand the Actor-Critic architecture, start here.
*   **`dapo_from_scratch`**
    *   **What is it**: Implementation of DAPO, a direct preference alignment optimization method.
*   **`reinforce++` / `remax` / `rloo`**
    *   **What is it**: A collection of RL variants. Used to compare different reinforcement learning strategies on LLMs. Great for academic research and digging into details.

### 2. Architecture & Pre-training
*Focuses on "what the model looks like" and "how it's baked".*

*   **`train_moe_from_scratch`** 
    *   **What is it**: Hand-coding a MoE (Mixture of Experts) model.
    *   **Highlights**: MoE is the current meta (e.g., DeepSeek-V3, Mixtral). This shows how the Router dispatches tasks and how Experts compute in parallel.
*   **`deepseek_learn`**
    *   **What is it**: Reproduction of DeepSeek-specific tech, such as **MLA (Multi-Head Latent Attention)**.
    *   **Highlights**: Unveils the technical details behind DeepSeek's fast inference and low VRAM usage.
*   **`train_llm_from_scratch`**
    *   **What is it**: A complete, albeit small, LLM training pipeline.
*   **`train_qwen3_next_from_scratch`**
    *   **What is it**: Experimental reproduction/prediction of the next-generation Qwen architecture.

### 3. 💧 Knowledge Distillation
*How to transfer the capabilities of a giant teacher to a small student.*

*   **`knowledge_distillation_llm`**: Teaching small models to mimic the output distribution (logits) of large models.
*   **`knowledge_distillation_embedding`**: Specifically for training stronger semantic vector models (essential for RAG).
*   **`knowledge_distillation_llm_cross_tokenizer`**: Solves the difficult problem of distillation when Teacher and Student use different vocabularies (a very practical engineering trick).

### 4. Multimodal & Vision
*Giving the model eyes.*

*   **`train_siglip_from_scratch`**: Reproducing Google's SigLIP, the foundation for visual encoders in multimodal models.
*   **`train_multimodal_from_scratch`**: Building a LLaVA-like architecture from scratch, connecting a Vision Transformer to an LLM.

### 5. RAG (Retrieval-Augmented Generation) & Data
*Real-world application scenarios.*

*   **`deep_research`** 
    *   **What is it**: A Deep Search Agent mimicking OpenAI's Deep Research.
    *   **Highlights**: Implements web search, link deduplication, and multi-step reasoning to let the model browse the web and write reports autonomously.
*   **`table_extract` & `pdf2markdown`** (🛠️ Practical Tools)
    *   **What is it**: Tools for handling PDF documents and extracting tables.
    *   **Highlights**: **The nemesis of RAG is PDF tables.** These tools were born to solve actual data cleaning pain points.
*   **`rag_demo`**: A basic RAG pipeline demonstration, including medical data examples.

### 6. Agents & Tool Use
*   **`langgraph_agent`**: Building complex agents with memory, loops, and state management using LangGraph.
*   **`all_to_tool_call`**: Universal tool conversion, turning natural language into standard Function Call formats.




