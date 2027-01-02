- By Nvidia
- dLLM 有什么问题？
	- lack of KV Cache
	- quality degradation when decoding multiple tokens simultaneously

---

## Introduction
- diffusion LLMs do not support key-value caching
	- a critical component in AR models for speeding up inference
- generation quality tends to degrade when decoding multiple tokens in *parallel*



