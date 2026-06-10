# Assessing the Benefits of Combining Advanced Deep Learning Techniques for Post-Disaster Building Damage Assessment from UAV Imagery (ECML PKDD 2026, ADS track) 

## 💡 Introduction

![alt text](pipeline.drawio.png)

This repo contains evaluation code for the paper "_Assessing the Benefits of Combining Advanced Deep Learning Techniques for Post-Disaster Building Damage Assessment from UAV Imagery_"

In this paper, we propose a hybrid framework that decouples detection from damage assessment, combining the precision of CV models with the reasoning power of LVLMs. A CV model first detects buildings and generates bounding boxes on the image that are then passed to an LVLM for damage classification and contextual interpretation. 

## 📢 News
- **May-05-27**- We're thrilled to share that our work has been accepted to _**ECML PKDD 2026**_

## LVLMs for evaluation
- Open-source LVLMs:
1. [Qwen3-VL 8B](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct)
2. [InternVL-3.5-8B]([https://huggingface.co/meta-llama/Llama-3.2-90B-Vision-Instruct](https://huggingface.co/OpenGVLab/InternVL3_5-8B))
- Proprietary LVLMs:
3. [GPT-5.1](*gpt-5.1-2025-11-13*)
4. [Gemini 3 Pro](*gemini-3-pro-preview*)

## Environment setting and dependencies
- For open-source models, please refer to the website of each model to download and setup environments.
- Dependent packages of models from OpenAI: openai=1.59.7
- Dependent packages of Gemini 3 Pro: google-generativeai=0.8.3
- For using proprietary LVLMs models, please add your API KEYs to file in folder "*./API_keys/keys.py*" before running these models.

Other necessary packages:
- pillow=11.1.0 
- scikit-learn=1.6.1

## Source code will be available soon ...

## 📜 Citation
Coming soon
