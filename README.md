# Wekeza LLM v5 — CoT Self-Instruct Fine-Tuning (DistilGPT2 + LoRA)

This project fine-tunes a DistilGPT2 language model using the LoRA method on a custom Kenyan finance dataset with Chain-of-Thought (CoT) reasoning instructions. The goal is to build a lightweight and domain-aware LLM, Wekeza v5, that generates step-by-step financial reasoning responses aligned with Kenyan investment needs.

## 🔍 Objective
To apply the **CoT-Self-Instruct** approach (Meta FAIR) to local Kenyan financial advice by training a LoRA-optimized DistilGPT2 model on manually curated CoT-style Q&A instructions.

## 🧾 Dataset
- File: `kenyan_finance_dataset_cot_v1.jsonl`
- Format: Alpaca-style (`instruction`, `input`, `output`) with step-by-step CoT reasoning in outputs.

## 🧠 Model
- Base model: `distilgpt2`
- Fine-tuning technique: **LoRA**
- Fine-tuned version: `distilgpt2-wekeza-finetuned_v5_cot_lora`
- Focus: Step-by-step responses to financial questions (e.g., comparing MMFs and fixed deposits, liquidity needs, interest rates).

## 📂 Outputs
- Model directory: `./distilgpt2-wekeza-finetuned_v5_cot_lora`
- Tokenizer and LoRA adapter saved locally
- Ready for inference in real-world Kenyan finance applications

## 📄 Paper Reference
Based on the paper:
> [CoT-Self-Instruct: Building High-Quality Synthetic Prompts for Reasoning and Non-Reasoning Tasks (Meta FAIR)](https://arxiv.org/abs/2304.03277)

## 🚀 Usage
You can load the fine-tuned model and tokenizer with:
```python
from transformers import AutoModelForCausalLM, AutoTokenizer
model = AutoModelForCausalLM.from_pretrained("./distilgpt2-wekeza-finetuned_v5_cot_lora")
tokenizer = AutoTokenizer.from_pretrained("./distilgpt2-wekeza-finetuned_v5_cot_lora")
