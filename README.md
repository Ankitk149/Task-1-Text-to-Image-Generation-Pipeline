# Task 1: Text-to-Image Generation Pipeline

## Objective

The objective of this project is to build a Text-to-Image Generation Pipeline using CLIP Text Encoder and Stable Diffusion. The system converts a natural language prompt into a synthetic image through text embedding generation and diffusion-based image synthesis.

## Technologies Used

- Python
- PyTorch
- Transformers
- Diffusers
- Matplotlib
- Stable Diffusion
- CLIP (Contrastive Language-Image Pretraining)

## Project Workflow

### 1. Text Preprocessing
A text prompt is provided by the user.

Example Prompt:

"A futuristic city at sunset, cyberpunk style, highly detailed"

### 2. Tokenization
The prompt is tokenized using the CLIP Tokenizer.

### 3. Text Embedding Generation
The tokenized text is passed through the CLIP Text Encoder to generate semantic embeddings.

### 4. Embedding Visualization
The generated embeddings are visualized using Matplotlib to understand the representation learned by the model.

### 5. Image Generation
Stable Diffusion v1.5 is used to generate an image from the textual description.

### 6. Save and Display Output
The generated image is saved in the outputs folder and displayed inside the notebook.

## Libraries Used

```python
import torch
import matplotlib.pyplot as plt
from transformers import CLIPTokenizer, CLIPTextModel
from diffusers import StableDiffusionPipeline
```

## Output

The model successfully generated a cyberpunk-style futuristic city image from the provided text prompt.

## Results

- Successfully generated text embeddings using CLIP.
- Visualized embedding representations.
- Generated high-quality synthetic images using Stable Diffusion.
- Saved generated outputs for further analysis.

## Folder Structure

```
TextToImage_Internship/
│
├── outputs/
├── screenshots/
├── task1_texttoimage_pipeline/
│   └── task1_texttoimage_pipeline.ipynb
│
└── README.md
```

## Conclusion

This project demonstrates the complete workflow of modern text-to-image generation using CLIP and Stable Diffusion. The pipeline converts textual descriptions into meaningful visual outputs through deep learning-based generative models.