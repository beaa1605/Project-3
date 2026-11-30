# CIS 2777 Project 3 – Generative AI

**Name:** Selina Balawi

## Introduction

For this project I used Ollama and the Llama 3 8B model to generate product descriptions for a fictional snack called Midnight Maple Pretzel Bites.

I wanted to see how changing the settings would affect the responses. I tested low variation and high variation using the same prompt.

## Setup

- Model: Llama 3 8B
- Tool: Ollama
- Language: Python
- Total runs: 10

## Low Variation

- Temperature: 0.2
- Top-p: 0.9
- Runs: 5

## High Variation

- Temperature: 0.9
- Top-p: 0.95
- Runs: 5

I used the same prompt for both tests so I could compare the results.

## Prompt Used

Write a short and vivid product description (120–180 words) for a fictional snack called "Midnight Maple Pretzel Bites." Include 3 sensory details and end with a one-sentence tagline.

## Results

### Low Variation

The five responses were very similar. Most talked about maple syrup and sweet flavors. They also mentioned crunchy pretzels and soft centers.

Some phrases were repeated across the responses. The writing style stayed consistent even though the descriptions were not exactly the same.

### High Variation

The high-variation responses had more differences. Some talked about forests and nighttime while others focused more on taste and texture.

The descriptions were more creative and used different wording. They still followed the original prompt.

## Generative Behavior Analysis

The results showed that the model did not generate exactly the same response every time.

In the low-variation test the descriptions had similar wording and focused on the same flavors and textures.

In the high-variation test the responses had more noticeable differences. Some focused on nighttime and forests while others described the taste and texture differently.

Even with these differences the model followed the main instructions in the prompt.

## Structure vs. Randomness

The low temperature produced more predictable responses. The model followed a similar writing pattern in most of the runs.

The high temperature produced more variety. The descriptions had different phrases and ideas even though the prompt stayed the same.

This shows that the model can keep a similar structure while still producing different results.

## Effect of Generation Parameters

The low-variation test used a temperature of 0.2 and a top-p of 0.9.

The high-variation test used a temperature of 0.9 and a top-p of 0.95.

The higher settings produced more variety in the descriptions. The lower settings produced more predictable wording.

Since both settings changed between tests I cannot tell how much each setting affected the results on its own.

## Connection to Class Concepts

This project connects to probability and sampling. The model generates text by selecting possible next tokens based on probabilities.

Sampling allows the model to choose from possible tokens instead of always producing the same response.

This helps explain why the same prompt can produce different results.

## Reflection and Interpretation

I learned that small changes in generation settings can make a difference in AI responses.

The low-variation results were more consistent while the high-variation results were more creative.

I think variation is a feature of generative AI because it allows the model to create different responses instead of repeating the exact same wording.

Different responses can be useful when creating product descriptions or brainstorming ideas. However consistency is also important because businesses still need their product information to remain accurate.

## Conclusion

This project helped me understand how Ollama works with a local language model and how generation settings affect the output.

I was able to run the same prompt multiple times and compare the results. It showed me how temperature and top-p can affect creativity and consistency in generated text.