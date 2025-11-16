# Counter Speech Generation – Model Training Overview

This project explores multiple strategies for generating counter speech to hate speech, conditioned on one of five predefined *intentions*. The goal is to produce responses that are aligned with the selected intention while maintaining coherence and conversational quality.

## Intentions
The system generates counter speech according to five distinct intentions (e.g., *educational*, *empathetic*, *assertive*, etc.).  
Each method below incorporates the intention in a different way.

---

## Methods

### 1. **Five Separate Fine-Tuned Models (DialoGPT-Small)**
For this approach, five independent models were created—one per intention.  
Each model was fine-tuned from **DialoGPT-small** using only the training data corresponding to its intention.

**Pros**
- Strong intention-specific behavior  
- Stable and easy to train  

**Cons**
- Requires maintaining multiple models  
- No parameter sharing across intentions  

---

### 2. **Single Fine-Tuned Model With Prompted Intention (DialoGPT-Medium)**
In this approach, a single **DialoGPT-medium** model was fine-tuned.  
The intention is passed as part of the text prompt (e.g., `"<intention>: <input>"`).

**Pros**
- Only one model to maintain  
- Encodes intention directly through prompting  
- Achieved high performance in generation quality  

**Cons**
- Requires careful prompt formatting  
- Slightly larger model  

---

### 3. **Prompt Tuning**
A single base model is kept frozen while small, trainable *prompt vectors* (soft prompts) are learned.  
Each intention has its own learned prompt vector, which is prepended to the input during inference.

**Pros**
- Very parameter-efficient  
- Single shared base model  

**Cons**
- Performance weaker than full fine-tuning  
- Sensitive to training stability and initialization  

---

### 4. **LoRA Adapters per Intention**
Using **LoRA (Low-Rank Adaptation)**, separate lightweight adapters were trained for each intention on top of a shared DialoGPT base model.

**Pros**
- Efficient storage (small adapter files)  
- Allows intention-specific fine-tuning without duplicating the full model  

**Cons**
- Lower performance compared to full fine-tuning  
- Some intentions showed difficulty adapting reliably  

---

## Results Summary
Among the four approaches, **Method 1 (five separate models)** and **Method 2 (single model with intention prompt)** produced the best results in terms of both counter speech quality and intention alignment.

Prompt Tuning and LoRA performed well in terms of efficiency but did not match the generation quality of full fine-tuning approaches.

---