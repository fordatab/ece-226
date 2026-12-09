# Efficient Sequence Modeling & Attention Mechanisms
A study on KV-cache compression and memory-efficient attention mechanisms for on-device LLM inference.

We conduct three experiments in this repo:
1. KV cache stress test
2. Needle in a haystack test
3. Effective context window test

## References
- G. Kamradt. Needle In A Haystack: pressure testing LLMs. GitHub, 2023. https://github.com/gkamradt/needle-in-a-haystack
- Z. Liu et al. KIVI: a tuning-free asymmetric 2bit quantization for KV cache. ICML 2024.
- G. Xiao et al. Efficient streaming language models with attention sinks. ICLR 2024.
- Z. Zhang et al. H2O: heavy-hitter oracle for efficient generative inference of large language models. NeurIPS 2023.
- W. Kwon et al. Efficient memory management for large language model serving with PagedAttention. SOSP 2023.
- ECE 226 Lab 3 and Lab 5 by Prof. Farinaz Koushanfar. 
