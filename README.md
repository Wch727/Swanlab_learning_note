<div align="center">
  
# 🚀 Swanlab_learning_note


[![Powered by SwanLab](https://img.shields.io/badge/Powered%20by-SwanLab-438440)](https://swanlab.cn/)

[English](README_EN.md) | 简体中文

</div>

## 📖 项目简介

本仓库用于记录本人学习大语言模型（LLM）训练的完整过程、代码实践以及实验笔记。

## 📚 学习路线

| 章节 | 主要内容 | 进度 |
|------|----------|------|
| 第一章: 传统模型 | [BERT文本分类](https://docs.swanlab.cn/course/llm_train_course/01-traditionmodel/1.bert/README.html) | Todo |
| 第二章: 预训练 | [从0预训练自己的LLM](https://docs.swanlab.cn/course/llm_train_course/02-pretrain/1.qwen-pretrain/README.html) | Todo |
| 第三章: 微调 | [LoRA指令微调Qwen3-4B-Base](https://docs.swanlab.cn/course/llm_train_course/03-sft/3.glm4-instruct/README.html) | Todo |
| 第四章: 强化学习 | [GRPO训练模型玩数独](https://docs.swanlab.cn/course/llm_train_course/04-reinforce/3.sudoku_grpo/README.html) | Todo |
| 第五章: 评测 | [基于EvalScope模型评测](https://docs.swanlab.cn/course/llm_train_course/05-eval/1.evalscope/README.html) | Todo |
| 第六章: 语音模型 | [CosyVoice2实现派蒙语音的微调](https://docs.swanlab.cn/course/llm_train_course/07-audio/1.cosyvoice-sft/README.html) | Todo |

<!-- 💡 使用提示：当你完成某一章时，把表格里的 "Todo" 改成 "[Completed](./chapters/chapter_1/note.md)" 这样的链接即可 -->

## 📊 实验追踪

本项目使用 [SwanLab](https://swanlab.cn/) 进行实验追踪和可视化。所有训练过程、指标变化都会被完整记录。

```python
import swanlab

# 初始化实验
swanlab.init(
    # 4. 修改这里：改成你自己的项目名
    project="my-llm-learning",
    experiment_name="chapter1-bert"
)
