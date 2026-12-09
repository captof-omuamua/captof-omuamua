# Sisir Kausthubh

**Applied ML engineer · Physical AI and efficient inference · B.Tech CSE (AI), 2025**

I make AI systems faster and cheaper to run, and report speed and cost next to accuracy, against a baseline.

[Portfolio](https://captof-omuamua.github.io) · [LinkedIn](https://www.linkedin.com/in/sisir-kausthubh/)

**Hire me:** [Upwork](https://www.upwork.com/freelancers/~01c7de034bef5d603e) · [Fiverr](https://www.fiverr.com/sisir_k) · [Freelancer](https://www.freelancer.com/u/Sisirkausthubh99)

---

## A robot model, 7.7× faster at the same task success

[SmolVLA](https://github.com/captof-omuamua/efficient-smolvla-voice-to-action) is Hugging Face's open vision-language-action model: camera images and an instruction in, arm motions out. Two existing LeRobot settings plus one small change of mine, nothing retrained.

| Per decision | LeRobot defaults | Tuned |
| --- | :---: | :---: |
| Time, median | 111.0 ms | **14.4 ms** (7.7× faster) |
| Time, worst case (p99) | 147 ms | **16.8 ms** |
| GPU energy | 11.00 J | **1.44 J** (7.6× less) |
| Task success, same 400 LIBERO episodes | 82.00% | **82.00%** |

[![LeRobot defaults and tuned model side by side, with think-time and energy counters](https://raw.githubusercontent.com/captof-omuamua/efficient-smolvla-voice-to-action/main/media/meters_side_by_side_clean.gif)](https://github.com/captof-omuamua/efficient-smolvla-voice-to-action)

Measured in simulation on one RTX 5090 Laptop GPU. The cost: the first start compiles for about 2.5 minutes. The repo also has a voice-to-action demo (speech, a command router, then SmolVLA) on the same GPU.

---

## Answers from company filings, with checked page citations

[docs-rag-assistant](https://github.com/captof-omuamua/docs-rag-assistant) searches 84 SEC filings, answers, and checks in code that every shown quote is really on the cited page. One search and prompt, four answering models, 102 held-out FinanceBench questions, graded by a majority of three model judges:

| Answering model | Correct | Median time | Cost per 1,000 answers |
| --- | :---: | :---: | :---: |
| Gemma 4 26B, local (laptop GPU) | 64.7% | 3.8 s | electricity only |
| Claude Haiku 5.5 | 81.4% | 6.2 s | $0.90 |
| Claude Sonnet 5.5 | 85.3% | 7.5 s | $15.70 |
| Claude Opus 5.5 | **91.2%** | 9.8 s | $33.30 |

It refuses correctly 98–99% of the time when the company's filings are removed. I also ran it as a monitored serverless service on AWS with alarms, a cost circuit breaker and Terraform (the demo is now switched off). For reference, the FinanceBench paper reports 19% for GPT-4-Turbo RAG over a shared store, over a larger set of filings, graded by hand on 150 questions, so it is not a like-for-like comparison.

---

## More projects

| Project | What it does | Result |
| --- | --- | --- |
| [catalog-automation-agent](https://github.com/captof-omuamua/catalog-automation-agent) | Agent that fills in and checks product attributes from photos, with human review (LangGraph, MCP) | **79.2%** auto-tagged at **94.6%** accuracy; no lost or duplicate writes in a crash test |
| [visual-product-tagging](https://github.com/captof-omuamua/visual-product-tagging) | A 4B vision-language model, LoRA-tuned, tags attributes from photos | **85.3%** on ImplicitAVE (GPT-4V: 86.8%) |
| [document-extraction-pipeline](https://github.com/captof-omuamua/document-extraction-pipeline) | Receipts and GST invoices to checked data | **84.0** field F1 on CORD (Donut: 83.3, same scorer; 84.1 in paper) |
| [site-concierge](https://github.com/captof-omuamua/site-concierge) | Website chat assistant: answers only from the site's pages with cited sources; refuses and takes a lead when unsure | **86.7%** of unanswerable questions refused on a frozen 60-question test (20% false refusals, reported) |
| [lead-verify](https://github.com/captof-omuamua/lead-verify) | Cleans and verifies B2B lead lists: email, phone and domain checks, fuzzy dedupe, full change log | **99.6%** duplicate-pair F1 on synthetic 5,000-lead lists |
| [n8n-ai-workflows](https://github.com/captof-omuamua/n8n-ai-workflows) | Three n8n workflows with LLM steps: lead qualification, invoice inbox to sheet, daily digest; retries, idempotency, error handler | **53/53** end-to-end checks against local mocks |
| [sheet-doctor](https://github.com/captof-omuamua/sheet-doctor) | Messy Excel/CSV to a cleaned workbook, issue log and dashboard | Found **99.96%** of 5,283 planted problems; all 4,558 auto-fixes correct |
| [scrape-kit](https://github.com/captof-omuamua/scrape-kit) | Config-driven scraper with validation, crash-safe resume and change reports | 1,000 products from 1,050 pages, **100%** of records valid |

---

## Open source and talks

- **LeRobot [#4634](https://github.com/huggingface/lerobot/pull/4634)** (SmolVLA speed-up): benchmarked it on an RTX 5090 Laptop GPU, now listed in the PR description, and reported a test failure with a newer `transformers` that the author then fixed.
- **LeRobot [#5186](https://github.com/huggingface/lerobot/pull/5186)** (GR00T N1.7 CUDA graph): reviewed and tested it; found that deep-copying the action head failed after the first graphed run, and re-tested the author's fix.
- **awesome-stereoscopy:** 10 merged pull requests.
- **Talk:** SmolVLA lightning talk, NVIDIA Jetson AI Lab Research Group call, 10 Nov 2026.

---

<details>
<summary><b>Earlier work: speech, Indian languages, vision, RL and coursework</b></summary>
<br>

### More ML work

| | Project | What's inside |
| :---: | --- | --- |
| 📈 | [Retail sales forecasting](https://github.com/captof-omuamua/Retail-Sales-and-Time-Series-Forecasting) | Chronological folds, a separate holdout and baselines; Random Forest cut error 11% vs a seasonal baseline. |
| 🦙 | [LLM fine-tuning](https://github.com/captof-omuamua/Generative-AI-and-LLM-Fine-Tuning) | Llama 3.2 3B conversational fine-tuning with Unsloth, 4-bit loading and LoRA. |
| 🎬 | [AI short video generator](https://github.com/captof-omuamua/ai-short-video-generator) | Next.js app: topic → AI script, images, narration and captions → Remotion preview. Prototype (2024). |
| 🗣️ | [Tamil → Telugu speech translation](https://github.com/captof-omuamua/Ensemble-Transformer-Model-for-Speech-to-Speech-Translation-Tamil-to-Telugu-) | Whisper ASR → transformer translation → MMS speech synthesis, with model comparisons. |
| 📝 | [Tamil text summarization](https://github.com/captof-omuamua/extractive-abstractive-tamil-summarization) | Three extractive methods vs fine-tuned mBART/mT5, compared with ROUGE. |
| 🎨 | [Video style transfer](https://github.com/captof-omuamua/Enhanced-Segmented-Neural-Style-Transfer-for-Real-Time-Video-Stylization) | Fast neural stylization with separate foreground and background video results. |

### Research and prototypes

| | Project | What it is | Status |
| :---: | --- | --- | --- |
| 🛡️ | [Tamil multimodal hate speech](https://github.com/captof-omuamua/tamil-multimodal-hate-speech) | IndicBERT text + ViT/ResNet video features, pseudo-labelling and synthetic data. | Research draft |
| 📰 | [Malayalam summarization](https://github.com/captof-omuamua/phase2-summarization) | From-scratch PyTorch Transformer for news-to-headline generation. | Research code |
| 🤖 | [Warehouse navigation (DDPG)](https://github.com/captof-omuamua/warehouse-navigation-ddpg) | Deep RL for goal-directed robot navigation in a Gazebo warehouse. | Report showcase |
| 🔤 | [Indic document OCR](https://github.com/captof-omuamua/indic-document-ocr) | Layout preparation and OCR utilities for Indic-script documents. | Utilities |
| 🏠 | [Smart home security](https://github.com/captof-omuamua/Smart-home-and-Smart-Security-System) | Raspberry Pi camera streaming, motion alerts and Arduino door control. | Hardware prototype |

### Coursework and notebook collections

- **Index:** [AI/ML project index](https://github.com/captof-omuamua/Colab-AI-ML-Projects): speech, translation, RL, vision and ML notebooks by topic
- **ML notebooks:** [Computer vision & CNNs](https://github.com/captof-omuamua/Computer-Vision-and-CNN-Experiments) · [Traffic sign recognition](https://github.com/captof-omuamua/Traffic-Sign-Recognition-using-CNN) · [NLP & text analytics](https://github.com/captof-omuamua/NLP-and-Text-Analytics) · [Airline sentiment LSTM](https://github.com/captof-omuamua/airline-sentiment-lstm) · [Indic translation](https://github.com/captof-omuamua/Indic-Language-Translation) · [RL experiments](https://github.com/captof-omuamua/Reinforcement-Learning-Experiments) · [RL exercises](https://github.com/captof-omuamua/reinforcement-learning-exercises)
- **Data & systems:** [Movie analytics (Spark)](https://github.com/captof-omuamua/movie-spark-analytics) · [COVID-19 analytics (Spark)](https://github.com/captof-omuamua/covid19-spark-analytics) · [Cloud task scheduling](https://github.com/captof-omuamua/cloud-task-scheduling) · [Web & storage automation](https://github.com/captof-omuamua/Python-Web-and-Storage-Automation) · [FTP/HTTP networking](https://github.com/captof-omuamua/ftp-http-network-programming)
- **Design studies & web:** [Multilingual meeting summarizer](https://github.com/captof-omuamua/multilingual-meeting-summarizer) · [Flask student registration](https://github.com/captof-omuamua/flask-student-registration) · [Tuiter web UI](https://github.com/captof-omuamua/tuiter-web-coursework) · [File encryption tool](https://github.com/captof-omuamua/file-encryption-tool) · [Nand2Tetris](https://github.com/captof-omuamua/Nand2tetris)

</details>

---

**Tools:** PyTorch · torch.compile · vLLM · Hugging Face · LeRobot · LoRA/QLoRA · LangGraph · MCP · Qdrant · Docling · FastAPI · Docker · Terraform · AWS

<sub>Each project README covers setup, data and results. Datasets, model weights and third-party components keep their own licences.</sub>
