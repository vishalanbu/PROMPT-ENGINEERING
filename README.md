# Generative AI and Large Language Models (LLMs)

![Generative AI and Large Language Models report cover](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/cover.svg)

<p align="center">
  <strong>Comprehensive Laboratory Report</strong><br>
  Fundamentals • Architectures • Applications • Scaling
</p>

---

## Aim

To develop a clear and comprehensive understanding of Generative Artificial Intelligence and Large Language Models (LLMs), including their foundational concepts, major architectures, training processes, real-world applications, limitations and the impact of scaling.

## Experiment

Prepare a technical report covering the following exercises:

1. Explain the foundations of Generative AI and its relationship with AI, Machine Learning and Deep Learning.
2. Study major generative architectures, including GANs, VAEs, Diffusion Models and Transformers.
3. Explain Large Language Models, their architecture, training and text-generation process.
4. Discuss applications, limitations, ethical considerations and future directions.
5. Examine how model size, training data and computational resources influence LLM performance.

## Algorithm

### Step 1: Define scope and objectives
1.1 Identify the report's educational and technical goals.  
1.2 Define the target audience as undergraduate students and AI beginners.  
1.3 List the core topics: AI foundations, generative architectures, LLMs, training, applications and scaling.

### Step 2: Create the report structure
2.1 Prepare a title page.  
2.2 Write an abstract describing the report.  
2.3 Organize the table of contents.  
2.4 Introduce Artificial Intelligence and Generative AI.  
2.5 Divide the main body into focused technical sections.  
2.6 Add a conclusion and references.

### Step 3: Research and collect information
3.1 Refer to foundational research papers and official technical documentation.  
3.2 Collect definitions, architecture details and examples.  
3.3 Verify technical statements and cite relevant sources.

### Step 4: Develop the content
4.1 Explain each concept using simple and accurate language.  
4.2 Describe how each model architecture works.  
4.3 Add examples, comparisons and key terminology.  
4.4 Distinguish established facts from simplified illustrations.

### Step 5: Add visual and technical material
5.1 Create a separate diagram for each major architecture.  
5.2 Add process diagrams for model training and text generation.  
5.3 Include comparison tables and concise technical examples.

### Step 6: Review and validate
6.1 Check grammar, spelling and readability.  
6.2 Verify that diagrams match the explanations.  
6.3 Review technical accuracy and references.  
6.4 Avoid presenting illustrative examples as measured experimental results.

### Step 7: Finalize the report
7.1 Arrange sections in a logical order.  
7.2 Check the rendered Markdown and image paths on GitHub.  
7.3 Prepare the report for submission or PDF export.

---

# Output

The following sections form the completed report. Each diagram is stored separately in the `assets/` folder and embedded beside its related explanation.

## 1. Introduction to Artificial Intelligence and Machine Learning

Artificial Intelligence (AI) is the broad field of creating computer systems that perform tasks associated with human intelligence, such as reasoning, perception, language processing and decision-making.

Machine Learning (ML) is a subset of AI in which systems learn patterns from data. Deep Learning (DL) is a subset of ML that uses neural networks with multiple layers to learn complex representations.

![Nested relationship between AI, machine learning and deep learning](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/ai-ml-dl.svg)

**Example:** An email spam filter can learn from previously labelled messages and use those patterns to classify new emails. A rule-based AI system might flag a message because it contains a suspicious sender address, while an ML spam filter learns patterns from thousands of labelled spam and legitimate messages. A deep-learning model may learn more complex relationships between words, links and message structure.

## 2. Fundamentals of Generative AI

Generative AI refers to models that learn statistical patterns from training data and use those patterns to create new content. Depending on the model, the output may be text, images, audio, video or code.

### 2.1 How Generative AI works

A simplified generation process is:

1. A user provides an instruction or input, commonly called a prompt.
2. The system converts the input into a representation the model can process.
3. The trained model processes the representation using learned parameters.
4. A decoding or generation procedure produces an output.
5. The output is returned to the user.

![Generative AI inference workflow](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/genai-workflow.svg)

**Worked example — text generation:** Prompt: `Write a two-line explanation of photosynthesis for a school student.` A language model processes the instruction and generates a short explanation, for example: `Plants use sunlight to make food from water and carbon dioxide. This process is called photosynthesis.` The wording is an illustrative sample, not a recorded model experiment.

The diagram represents inference at a high level. Training is a separate earlier process in which model parameters are learned from data.

### 2.2 Examples of generated content

| Output type | Example task |
|---|---|
| Text | Drafting an explanation or summary |
| Image | Creating an illustration from a prompt |
| Audio | Generating speech from text |
| Video | Creating or extending a short video |
| Code | Suggesting a function or test case |

## 3. Major Generative AI Architectures

Different architectures learn to represent and generate data in different ways. The following are important examples.

### 3.1 Generative Adversarial Networks (GANs)

A GAN contains two neural networks trained in competition:

- **Generator:** Produces synthetic samples from a random input.
- **Discriminator:** Estimates whether a sample comes from real training data or from the generator.

During training, the generator attempts to create more realistic samples while the discriminator attempts to distinguish generated samples from real ones. Their competing objectives drive learning.

![GAN generator and discriminator architecture](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/gan-architecture.svg)

**Example:** A GAN trained on a dataset of flower photographs can generate a new flower-like image. During training, the generator creates a candidate flower image; the discriminator compares it with real training images and provides a learning signal. The generated result is synthetic and may contain visual defects.

### 3.2 Variational Autoencoders (VAEs)

A Variational Autoencoder learns a probabilistic latent representation of input data.

- **Encoder:** Maps the input to parameters of a latent probability distribution, commonly represented by a mean and variance.
- **Latent sampling:** A latent vector is sampled using the learned distribution.
- **Decoder:** Uses the sampled vector to reconstruct the input or generate a new sample.

![VAE encoder latent space and decoder](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/vae-architecture.svg)

**Example:** Imagine a VAE trained on handwritten digits from the MNIST dataset. The encoder maps an image of the digit `3` to a latent distribution. A vector sampled from that distribution is passed to the decoder, which reconstructs a digit-like image. Nearby latent points can often decode into visually similar digits.

### 3.3 Diffusion Models

Diffusion models learn to generate data by reversing a gradual noising process.

During training, noise is progressively added to data. The model learns to estimate or remove the noise at different steps. During generation, the model starts with noise and repeatedly denoises it to produce a sample.

![Forward noising and reverse denoising process in diffusion models](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/diffusion-process.svg)

**Example:** A user enters `a red bicycle parked beside a tree in a quiet street`. A text-to-image diffusion model starts from a noisy representation and progressively denoises it while conditioning on the prompt. The final image is a generated interpretation; details may differ from the exact instruction.

### 3.4 Comparison of GANs, VAEs and Diffusion Models

| Feature | GAN | VAE | Diffusion model |
|---|---|---|---|
| Main components | Generator and discriminator | Encoder and decoder | Noise process and denoising network |
| Learning idea | Adversarial training | Probabilistic latent representation | Learn reverse denoising |
| Common use | Synthetic image generation | Representation learning and generation | Image, audio and other data generation |
| Key consideration | Training can be unstable | Outputs may be less sharp in some settings | Generation can require many denoising steps |

## 4. Introduction to Large Language Models

A Large Language Model is a neural network trained on large text datasets to model language. Many modern LLMs use Transformer-based architectures.

LLMs can perform tasks such as:

1. Answering questions.
2. Summarizing documents.
3. Drafting and rewriting text.
4. Translating languages.
5. Explaining technical concepts.
6. Assisting with software development.

### 4.1 Important terminology

| Term | Meaning |
|---|---|
| Token | A unit of text processed by the model; it may be a word, part of a word or character grouping |
| Parameter | A learned numerical value in the model |
| Prompt | The input or instruction given to the model |
| Inference | Using a trained model to produce an output |
| Context window | The amount of tokenized context a model can process in one interaction |
| Embedding | A numerical vector representation of a token or other input |

### 4.2 How an autoregressive LLM generates text

Many widely used language models generate text by predicting one token at a time. The model processes the current context, calculates scores for possible next tokens, selects a token according to its decoding strategy, and repeats.

![Autoregressive LLM next-token generation workflow](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/llm-next-token.svg)

**Worked example:** Suppose the prompt is `The capital of France is`. The model calculates scores for possible next tokens. A token corresponding to ` Paris` may receive a high score. After selecting it, the model can continue generating further tokens. Token boundaries do not always match complete words, so the actual tokenization can differ from this simplified sentence example. This is an illustration, not a measured probability from a specific model.

## 5. Transformer Architecture

The Transformer architecture was introduced in the 2017 paper *Attention Is All You Need*. It uses attention mechanisms to process relationships between tokens and can be trained efficiently in parallel during many training operations.

### 5.1 Important components

1. **Token embeddings:** Convert token IDs into numerical vectors.
2. **Positional information:** Provides information about token order.
3. **Self-attention:** Allows token representations to incorporate information from other relevant tokens.
4. **Feed-forward network:** Applies learned transformations to token representations.
5. **Residual connections and normalization:** Help information and gradients flow through deep networks.
6. **Output layer:** Converts the final representation into scores for possible output tokens in a language model.

![Simplified decoder-style Transformer block](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/transformer-architecture.svg)

**Simple self-attention example:** In the sentence `The animal did not cross the road because it was tired`, the word `it` needs context to understand its reference. Self-attention allows the representation of `it` to use information from other words in the sentence. Attention weights are learned and computed from the input; this example explains the intuition rather than showing actual numerical weights.

The diagram shows a simplified decoder-style block. The original Transformer encoder–decoder architecture and encoder-only models use different attention arrangements.

### 5.2 GPT and BERT

**GPT (Generative Pre-trained Transformer)** is commonly based on a decoder-only Transformer and is designed for autoregressive text generation.

**BERT (Bidirectional Encoder Representations from Transformers)** is an encoder-based Transformer model. It learns contextual representations using information from both directions of a sequence.

| Model family | Typical architecture | Common objective / use |
|---|---|---|
| GPT-style | Decoder-only | Autoregressive generation |
| BERT-style | Encoder-only | Contextual language understanding |
| Original Transformer | Encoder–decoder | Sequence-to-sequence tasks |

## 6. Training Process and Data Requirements

Training allows a model to learn patterns by adjusting its parameters according to an objective function. A simplified LLM development pipeline includes:

1. **Data collection:** Gather suitable text, code and other permitted data.
2. **Data preparation:** Filter low-quality material, remove duplicates and prepare datasets.
3. **Tokenization:** Convert text into token IDs.
4. **Pre-training:** Optimize the model on a language-learning objective, often next-token prediction for autoregressive LLMs.
5. **Post-training:** Adapt the model to follow instructions or preferences using suitable fine-tuning and alignment methods.
6. **Evaluation:** Assess quality, robustness, safety and task performance.
7. **Deployment and monitoring:** Serve the model and monitor its behavior over time.

![Typical LLM training and evaluation pipeline](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/llm-training.svg)

### 6.1 Data and compute requirements

- **Data quality:** Incorrect, duplicated or biased data can affect model behavior.
- **Data diversity:** A broad range of suitable examples can improve coverage of language and tasks.
- **Compute resources:** Training large neural networks requires substantial processing hardware and energy.
- **Evaluation data:** Separate evaluation sets help estimate model performance beyond its training examples.

**Example — next-token pre-training:** Consider the training text `Birds can fly`. The model receives a token sequence and is trained to predict the next token from the preceding context. Across a very large collection of examples, its parameters are adjusted to reduce prediction error. Later instruction fine-tuning may use pairs such as an instruction (`Explain gravity simply`) and a suitable response.

The exact process differs between model developers. Not every model uses the same datasets, training objective or post-training method.

## 7. Applications of Generative AI

Generative AI is used in many domains. It can assist people with drafting, summarization, content creation and information processing.

![Generative AI application areas](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/applications.svg)

| Domain | Example application | Important consideration |
|---|---|---|
| Education | Practice questions and explanations | Verify facts and encourage learning |
| Software | Code suggestions and test drafts | Review and test generated code |
| Healthcare | Research and documentation support | Qualified clinical oversight is essential |
| Creative work | Image, audio and story drafts | Check rights and attribution |
| Business | Drafting and document analysis | Protect confidential information |
| Accessibility | Translation and speech assistance | Evaluate accuracy for the intended users |

## 8. Limitations and Ethical Considerations

Generative AI systems are useful, but their outputs should not automatically be treated as correct.

### 8.1 Technical limitations

1. **Hallucination:** A model may generate plausible-sounding but incorrect information.
2. **Bias:** Patterns in training data can lead to unfair or unbalanced outputs.
3. **Limited context:** A model may not retain or process information beyond its context limits.
4. **Knowledge limitations:** A model may not know recent events unless connected to current information sources.
5. **Resource requirements:** Training and serving large models can be computationally expensive.

### 8.2 Responsible use

- Protect personal, sensitive and confidential information.
- Verify important claims using reliable sources.
- Review generated code before execution.
- Respect copyright, licensing and attribution requirements.
- Keep human oversight for high-impact decisions.
- Test systems for bias, security and misuse.

**Example:** An AI-generated medical explanation should not replace diagnosis or treatment advice from a qualified healthcare professional.

## 9. Impact of Scaling in LLMs

Scaling refers to changing model size, training data and computational resources. These factors interact; increasing one factor alone does not guarantee better performance.

### 9.1 Three dimensions of scaling

- **Model size:** Number of parameters and architectural capacity.
- **Training data:** Quantity, quality, diversity and relevance of examples.
- **Compute:** Processing hardware and total computational budget used during training.

![Model size, data and compute as dimensions of LLM scaling](https://raw.githubusercontent.com/DhivakarBhaskar/PROMPT-ENGINEERING/main/assets/scaling.svg)

### 9.2 Potential effects

With an appropriate training strategy, scaling can improve performance on some language and reasoning benchmarks. However, results depend on data quality, model design, training methods and evaluation tasks. Scaling can also increase training cost, inference latency, energy use and deployment complexity.

### 9.3 Important principle

**Example — choosing a model for a task:** A small model may be sufficient to classify support tickets into `billing`, `technical` or `account` categories. A much larger model may be more capable at summarizing long technical documents, but can cost more and respond more slowly. The appropriate choice should be tested on representative tasks and evaluated for quality, latency and cost.

A larger model is not automatically the best model for every task. Efficient architecture, suitable data, careful evaluation and responsible deployment are also important.

## 10. Future Trends in Generative AI

1. **Multimodal models:** Systems that work with combinations of text, images, audio and video.
2. **AI agents:** Systems that can plan and perform sequences of tasks with appropriate permissions and oversight.
3. **Smaller efficient models:** Models optimized for lower cost, latency and local deployment.
4. **Retrieval-augmented generation:** Systems that retrieve relevant external information to ground generated responses.
5. **Responsible AI:** Better evaluation, transparency, privacy protection and safeguards.

**Practical example — Retrieval-Augmented Generation (RAG):** A college chatbot may first search an approved collection of college regulations for the attendance policy. It then gives the retrieved text to an LLM and asks it to answer the student's question using that source. RAG can make an answer more grounded in the supplied documents, but retrieval can still miss relevant information and the generated answer must be checked.

These are active areas of development; their capabilities and adoption will continue to evolve.

## 11. Conclusion

Generative AI is an important area of Artificial Intelligence that enables systems to produce new content based on patterns learned from data. GANs, VAEs and Diffusion Models demonstrate different approaches to data generation, while Transformer-based architectures have become central to many modern language models.

Large Language Models learn from large datasets and generate text through learned language representations. Their development involves data preparation, pre-training, post-training, evaluation and deployment. Model size, training data and compute all influence performance, but they must be balanced with cost, quality and safety.

Generative AI has applications in education, software, healthcare, creative work and business. Responsible use requires verification, privacy protection, fairness and human oversight.

## 12. References

1. Vaswani, A. et al. (2017). [Attention Is All You Need](https://arxiv.org/abs/1706.03762). NeurIPS.
2. Goodfellow, I. et al. (2014). [Generative Adversarial Nets](https://arxiv.org/abs/1406.2661). NeurIPS.
3. Kingma, D. P. and Welling, M. (2013). [Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114).
4. Ho, J., Jain, A. and Abbeel, P. (2020). [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239).
5. Devlin, J. et al. (2018). [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/abs/1810.04805).
6. Brown, T. B. et al. (2020). [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165).
7. Kaplan, J. et al. (2020). [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361).
8. [OpenAI research](https://openai.com/research/).
9. [Google DeepMind research](https://deepmind.google/research/).
10. [Hugging Face documentation](https://huggingface.co/docs).

---

## Result

A structured report on the fundamentals of Generative AI and Large Language Models was prepared. It covers foundational concepts, major architectures, LLM training and generation, applications, limitations, scaling and future trends, supported by original explanatory diagrams.

> **Note:** This repository contains a literature-based educational report. It does not claim that a live benchmark or hands-on comparison of commercial LLMs has been performed.
