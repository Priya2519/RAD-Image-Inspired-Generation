# 🎨 RAD Image-Inspired Generation
An Image Generation System that automatically understands an input image and generates 4 new images inspired by it using NVIDIA NIM, VLM, LLM and Diffusion Models.

Built as part of the NVIDIA Course: Rapid Application Development using Large Language Models

## 📌 Problem Statement
Text-to-image models work well in theory, but in practice they just do image retrieval - they copy images from training data.

When a user gives a normal human prompt, the diffusion model generates garbled output, unreadable text and messy images.

This project solves it by adding an intermediate text-to-text step that converts a regular prompt into a diffusion-friendly prompt.

## ⚙️ How It Works
This system uses 3 specialized AI stages:

### 1. 👁️ VLM - Image Description Agent
- Takes an input image / image URL as input
- Understands what is inside the image
- Generates a detailed text description of the image

### 2. ✍️ LLM - Prompt Synthesis Agent
- Takes the long VLM description as input
- Rewrites it into 4 short, clean, diffusion-friendly prompts
- Adds style words like cinematic, photorealistic, watercolor, cyberpunk
- Model Used: nvidia/Llama-3.1-Nemotron-Nano-VL-8B-V1

### 3. 🎨 Diffusion Model - Image Creation Agent
- Takes the 4 prompts as input
- Generates 4 distinct new images
- Model Used: stabilityai/stable-diffusion-xl-base-1.0 (SDXL)

**Workflow:** Input Image → VLM Description → LLM Prompt Synthesis → Diffusion Model → 4 New Images

## 🛠️ Tech Stack
- **Language:** Python
- **Framework:** LangChain, LangGraph
- **LLM:** NVIDIA NIM (Llama-3.1-Nemotron)
- **VLM:** NVIDIA Visual Language Model
- **Diffusion Model:** Stable Diffusion XL Base 1.0
- **Concept:** RAD, Prompt Engineering, Image-Inspired Generation
- **Tools:** Jupyter Notebook / Google Colab

## ✨ Key Features
- Generates 4 distinct images from 1 input image
- LLM-based prompt rewriting for better image quality
- Fixes garbled output from direct generation
- Single turn-key function `generate_images_from_image()`
- Fast prototyping using RAD methodology
- Modular stages - easy to change VLM, LLM or Diffusion model

## 📂 Project StructureRAD-Image-Generation/
│
├── image_generation.ipynb   # Main code - Task 1 to Task 4
├── requirements.txt         # Dependencies
├── README.md                # Project documentation
└── .env.example             # Example env filejavascript
## 🚀 How To Run

### 1. Clone the repo
```bash
git clone https://github.com/Priya2519/RAD-Image-Generation.git2. Install dependenciesbashpip install -r requirements.txt3. Add your NVIDIA API Key
Create a .env file:javascriptNVIDIA_API_KEY=your_api_key_here4. Run the projectbashjupyter notebook image_generation.ipynbThen run Task 1, 2, 3 and finally Task 4.
📊 Example Output
Input: 1 Image
Output:
Image 1: Starry Night SkyImage 2: Abstract Colourful PaintingImage 3: Art Gallery with FramesImage 4: Cyberpunk Neon Hall🎯 What I Learned
How to build RAD applications using LLMsHow VLM + LLM + Diffusion Model work together in one pipelineHow Prompt Engineering improves image generation qualityHow to use LangGraph for chaining AI modelsHow to integrate NVIDIA NIM LLMs🔮 Future Improvements
Add Streamlit UI to upload any imageAdd user control for style - cartoon, realistic, paintingAdd image editing - change background, colour, styleAdd parallel generation for faster outputAdd download button for generated images👩‍💻 Author
Priya Dharshini V G
LinkedIn: https://www.linkedin.com/in/priya-dharshini-v-g/
GitHub: https://github.com/Priya2519
📜 Certificate
This project was built as part of NVIDIA Certified Course: Rapid Application Development using Large Language Models
