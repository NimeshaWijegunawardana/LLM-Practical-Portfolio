Fine-Tuning an LLM using LoRA/QLoRA 

Tasks completed

1. Installed the required libraries: Transformers, Datasets, PEFT, TRL, Accelerate, and BitsAndBytes.
2. Checked GPU availability, GPU type, and memory, and explored why GPUs are useful for fine tuning LLMs.
3. Selected HuggingFaceTB/SmolLM2-135M-Instruct as the transformer.
4. Imported 'bitext/Bitext-customer-support-llm-chatbot-training-dataset' from hugging face.
5. Configured LoRA using the PEFT library, with QLoRA (4-bit quantization) where supported.
6. Fine-tuned the model using Hugging Face TRL's SFTTrainer.
7. Tested the original and fine-tuned models using the same questions, including unseen questions, and compared their responses.

Technologies used - transformers , fine tuning (loRA, QloRA) , python, accelerate, BitsAndBytes, PEFT

