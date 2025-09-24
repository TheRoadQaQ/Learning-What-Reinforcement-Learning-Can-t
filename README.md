<h1 align="center"> Learning What Reinforcement Learning Can't: Interleaved Online Fine-Tuning for Hardest Questions</h1>

---

# Getting Started

## Installation

You can install ReLIFT dependencies by running the following commands:
```bash
conda create -n relift python=3.10
conda activate relift
cd relift
pip install -r requirements.txt
pip install -e .
cd verl
pip install -e .
```
Using vllm==0.8.3 is also fine. Please check the official vLLM documentation for instructions on how to upgrade.

If you encounter issues when installing flash-attn, we recommend you to install it here 
[flash-attn](https://github.com/Dao-AILab/flash-attention/releases/tag/v2.7.3). For example, we use this version. 
```bash
wget https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu12torch2.4cxx11abiFALSE-cp310-cp310-linux_x86_64.whl
pip install flash_attn-2.7.3+cu12torch2.4cxx11abiFALSE-cp310-cp310-linux_x86_64.whl
```

## Repo Structure

This repository includes:

- `ReLIFT`: Codes for training ReLIFT, interleaved with fine-tuning for hardest questions. Our main code changes are in ReLIFT/verl/verl/relift.
- `dataset`: Dataset for training and evaluating ReLIFT. 
- `examples`: Example script to train ReLIFT.
- `eval_scripts`: Evaluation scripts.

---

# Introduction

ReLIFT, a training method that interleaves RL with online FT, achieving superior performance and efficiency compared to using RL or SFT alone.

![overview](./figures/framework.png)

### Key Highlights:
- **RL Interleaved with Fine-Tuning:** Combines RL with online fine-tuning, enabling the model to learn aspects that RL alone cannot capture.
- **Efficient Online Fine-Tuning:** Requires only 13% of demonstration data, focusing exclusively on areas where RL falls short.
- **Superior Performance:** Achieves better performance and efficiency compared to using RL or SFT alone.

---

## Training
We provide three example script to train. You can run the following command to train ReLIFT for different base models:

```bash
  sh ./examples/math-7b/train.sh
```

## Evaluation
We provide scripts to evalute. You can evaluate using the following command:

```bash
  sh ./eval_scripts/inference.sh
```


