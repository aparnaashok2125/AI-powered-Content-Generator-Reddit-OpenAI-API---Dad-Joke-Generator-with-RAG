# AI-powered Content Generator (Reddit-OpenAI API) - Dad-Joke-Generator with RAG

# Dad Joke Generator with RAG

In this notebook, we'll build a **Dad Joke Mod** using **Retrieval-Augmented Generation (RAG)**.

### What is RAG?
RAG (**Retrieval-Augmented Generation**) is an AI technique where:
1. You **retrieve** information from an external source (like Reddit).  
2. You **feed that context** into a language model.  
3. The model then **generates an answer** using both its own knowledge + the retrieved data.  

---

## Project Workflow
- Input: You provide a **topic** (e.g., `"airplanes"`)  
- Retrieval: Fetch top jokes from **r/dadjokes** (Reddit API)  
- Augmentation: Pass those joke snippets to GPT-4  
- Generation: Produce **a brand-new dad joke**  
