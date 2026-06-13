# 🌊 Pokémon Name Generator using WaveNet

![Python](https://img.shields.io/badge/Python-3.x-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)
![WaveNet](https://img.shields.io/badge/Architecture-WaveNet-purple)
![Language Model](https://img.shields.io/badge/Type-Character%20Level%20Language%20Model-success)
![Generative AI](https://img.shields.io/badge/Task-Name%20Generation-orange)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

A character-level **WaveNet-inspired language model** built from scratch in **PyTorch** that learns naming patterns from Pokémon names and generates entirely new Pokémon-inspired names one character at a time.

Inspired by Andrej Karpathy's **Neural Networks: Zero to Hero** series.

---

# 🚀 Project Overview

This project extends earlier experiments with:

- Bigram Count Models
- Neural Bigram Models
- Multi-Layer Perceptrons (MLPs)

and explores how deeper architectures improve generation quality.

Instead of predicting full names directly, the model repeatedly predicts:

```text
Current Context → Next Character
```

until a complete name is formed.

---

# 🏗️ Model Architecture

```text
Character Context
       │
       ▼
Character Embeddings
       │
       ▼
Linear Layer
       │
       ▼
Batch Normalization
       │
       ▼
tanh Activation
       │
       ▼
Context Compression
       │
       ▼
Repeated Blocks
       │
       ▼
Output Logits
       │
       ▼
Softmax
       │
       ▼
Next Character Prediction
```

---

# 🎮 Sample Generated Names

```text
exeggcute.
lilligant.
brambleghast.
budew.
skwovet.
prinpwin.
bounsweet.
stonjourner.
dhelmet.
cyclasta.
dodrio.
marill.
```

The model generates entirely new names by sampling from learned probability distributions.

---

# 📊 Visualizations Included

✅ Training Loss Curve  
✅ Character Embedding Visualization  
✅ Generated Name Samples  
✅ Interactive Prefix-Based Generation  

---

# 📚 Concepts Implemented

- Character-Level Language Modeling
- Embedding Layers
- Batch Normalization
- Hierarchical Context Learning
- Forward Propagation
- Backpropagation
- Cross Entropy Loss
- Probability Sampling
- Deep Neural Networks

---

# ⚙️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| PyTorch | Deep Learning |
| Matplotlib | Visualization |
| Jupyter Notebook | Development |

---

# 🎯 Key Learnings

Through this project I explored:

- Character embeddings
- Deep generative modeling
- Context aggregation
- Stable training using normalization
- Improvements over shallow architectures

---

# 📈 Evolution of Models

```text
Bigram Count
     ↓
Neural Bigram
     ↓
MLP
     ↓
WaveNet
```

Each stage introduced better context understanding and more meaningful generated outputs.

---

# 🔮 Future Improvements

- Larger datasets
- Residual connections
- Transformer architectures
- Attention mechanisms
- Temperature-controlled generation
- Interactive web deployment

---

# 📁 Repository Structure

```text
pokemon-name-generator-wavenet/
│
├── CNN_pokemon_name_generator.ipynb
├── names.txt
├── README.md
└── .gitignore
```

---

# 🙏 Acknowledgements

Special thanks to Andrej Karpathy for the outstanding **Neural Networks: Zero to Hero** series, which inspired and guided this implementation.

---

⭐ If you found this project interesting, consider giving it a star.
