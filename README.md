# 🎓 Magistral Math: Efficient Reasoning on SLMs

> **Full Fine-Tuning pipeline for Qwen3-1.7B on high-quality synthetic math datasets.**

This repository contains the research code used to create **[Qwen3-1.7B-Magistral-Math](https://huggingface.co/HAD653/qwen3-1.7b-magistral-math)**, a Small Language Model (SLM) specialized in mathematical reasoning using a "Chain-of-Thought" approach.

## 🚀 Project Overview

The goal of this project was to demonstrate that a small model (< 2B parameters) can achieve strong reasoning capabilities without relying on LoRA adapters, by using a **Data-Centric approach**.

* **Model:** Qwen3-1.7B-Base
* **Method:** Full Fine-Tuning (Bfloat16)
* **Infrastructure:** Unsloth on NVIDIA RTX 4090 (RunPod)
* **Cost Efficiency:** Total R&D cost < $25.

## 🧠 The "Magistral" Approach

Instead of training on raw datasets, the data was curated and restructured using a strong Teacher Model (GPT-OSS-120B) to enforce a strict reasoning format:

1.  **Problem:** Clear restatement of the question.
2.  **Reasoning:** Step-by-step logical derivation.
3.  **Answer:** Final result.

## 📂 Resources & Links

All artifacts produced during this project are available on Hugging Face:

* **🤗 Model:** [HAD653/qwen3-1.7b-magistral-math](https://huggingface.co/HAD653/qwen3-1.7b-magistral-math)
* **🤗 GGUF (Quantized):** [HAD653/qwen3-1.7b-magistral-math-gguf](https://huggingface.co/HAD653/qwen3-1.7b-magistral-math-gguf)
* **📚 Dataset:** [HAD653/GSM8K-OpenMath-MathReason-13k](https://huggingface.co/datasets/HAD653/GSM8K-OpenMath-MathReason-13k)

## 🛠️ Usage

The notebook `Qwen3_1.7B_Magistral_Math_SFT.ipynb` contains the complete training pipeline:
1.  Environment setup (Unsloth/TRL).
2.  Data formatting (Adding EOS tokens to prevent infinite generation).
3.  Full Fine-tuning in BF16.
4.  Inference testing.
5.  Export to GGUF (q4_k_m, q8_0, f16).

### Requirements
To reproduce this training, use a GPU environment with **Unsloth** pre-installed (e.g., RunPod Unsloth template).

```bash
pip install unsloth "xformers<0.0.27" "trl<0.9.0"
````

## ⚠️ Disclaimer

This code was developed as part of a "Piscine" project for **FabIA**. It is research code provided for reproducibility purposes. The datasets generation scripts are not included here but the resulting data is fully open-source on Hugging Face.

## 🤝 Credits

  * **Author:** HAD653
  * **Teacher Model:** GPT-OSS-120B
  * **Base Model:** Qwen Team & Unsloth

