# Privelope 3, language model for the browser version

These files are used by https://privelope.com/try.html. The page downloads them only after you turn the model on, checks their SHA-256 fingerprints and runs them in your browser. Your text is never sent here.

- Based on mmBERT-small (MIT licence, Center for Language and Speech Processing, Johns Hopkins University).
- Trained on: invented texts written by a language model on our own computer; invented contracts written by Claude (Anthropic) and GPT (OpenAI); paragraphs of Wikipedia (CC BY-SA 4.0, Wikipedia contributors), labelled by the model DeTars-PII (Apache License 2.0); a sample of OpenPII 1M (CC BY 4.0, Ai4Privacy, https://huggingface.co/datasets/ai4privacy/pii-masking-openpii-1m), converted to our labels.
- The .wasm file is ONNX Runtime Web (MIT licence, Microsoft Corporation).
- The model can miss a detail. Always read the sealed text before you send it.
