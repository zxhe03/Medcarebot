<h1 align="center">
MedCareBot
</h1>

<p align="center">
<strong>RAG-Enhanced Medical Conversational Assistant</strong><br>
Course Project | Uppsala University | January 2026
</p>

<p align="center">
<img src="https://img.shields.io/badge/LLM-Llama_3.2-blue"/>
<img src="https://img.shields.io/badge/Fine--Tuning-LoRA-green"/>
<img src="https://img.shields.io/badge/Retrieval-RAG-orange"/>
<img src="https://img.shields.io/badge/Vector_Search-FAISS-purple"/>
<img src="https://img.shields.io/badge/Interface-Gradio-red"/>
</p>

## Overview

MedCareBot is an LLM-based medical conversational assistant developed to explore domain-specific fine-tuning, retrieval-augmented generation, and responsible AI in healthcare.

The system integrates Llama-3.2-3B-Instruct with Low-Rank Adaptation (LoRA), medical knowledge retrieval, and a Gradio-based conversational interface.

The project investigates how fine-tuning and retrieval augmentation influence response quality, relevance, and conversational consistency.

## Demo

A demonstration of MedCareBot's interactive medical conversational interface built with Gradio.



https://github.com/user-attachments/assets/275a8cbf-04b1-4954-b962-cf5e1065816e



## Key Features

- Medical dialogue fine-tuning using LoRA
- Retrieval-Augmented Generation (RAG)
- FAISS-based similarity search
- Multi-turn conversational interaction
- Safety-oriented prompt design and output filtering
- Interactive Gradio interface

## System Architecture

<p align="center">
  <img src="system_overview.png" width="500" alt="MedCareBot System Architecture"/>
</p>

<p align="center">
  <em>MedCareBot system workflow integrating LoRA fine-tuning, retrieval-augmented generation, and conversational interaction.</em>
</p>

The system consists of five main components:


| Module | Function |
|---|---|
| Data Preprocessing | Text cleaning, filtering, and deduplication |
| LoRA Fine-Tuning | Domain adaptation of Llama 3.2 |
| RAG | Medical knowledge retrieval |
| Response Generation | Context-aware medical dialogue generation |
| User Interface | Multi-turn interaction through Gradio |

## Dataset

The project uses the ChatDoctor-HealthCareMagic-100k dataset for medical dialogue fine-tuning.

- Text normalization
- Quality filtering
- Duplicate removal
- Instruction formatting
- Training and validation split (90/10)

## Evaluation

Three model configurations were evaluated:

- Base Llama 3.2
- Llama 3.2 + LoRA
- Llama 3.2 + LoRA + RAG

| Metric | Base | LoRA | LoRA + RAG |
|---|---:|---:|---:|
| BLEU | 0.0050 | **0.0107** | 0.0088 |
| ROUGE-L | 0.1352 | **0.1684** | 0.1593 |
| BERTScore-F1 | 0.7995 | **0.8128** | 0.8075 |
| BLEURT | -1.4118 | -1.4118 | -1.4118 |

## Key Findings

- LoRA fine-tuning improved lexical overlap and semantic similarity compared with the base model.
- RAG augmentation did not consistently improve the automatic evaluation scores.
- Retrieval relevance and context quality remain important challenges for medical conversational systems.

These results reflect text-generation evaluation and do not establish clinical accuracy or medical safety.

## My Contributions

Contributed collaboratively to multiple stages of the project, including:

- Data preprocessing
- LLM fine-tuning
- RAG integration
- Application development
- Model evaluation and result analysis

## Technologies

<p align="left">
<img src="https://skillicons.dev/icons?i=python,pytorch" />
<img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" width="48" height="48" alt="Hugging Face"/>
</p>

Llama 3.2 · LoRA · RAG · FAISS · Gradio

## Project Information

- University: Uppsala University
- Course Code: 1RT730
- Completed: January 2026
- Team Members: Youya Zhang, Zixuan He, Chenyang Wang

## Original Repository

This project was developed collaboratively as a university course project.

[Original Team Repository](https://github.com/YouyaZhang/LLM_Project)

## Disclaimer

This project is an educational research prototype.
It is not clinically validated and is not intended for medical diagnosis, treatment, or professional medical advice.
