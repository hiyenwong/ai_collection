---
name: spiketoken-learning-subword-vocabularies-and-tokenizing
description: "SpikeToken: Learning Subword Vocabularies and Tokenizing Bytes with Spiking Networks"
tags: [cs.NE]
source: arxiv
arxiv_id: 2611.39140
utility: 0.87
published: 2026-11-28
---

# SpikeToken: Learning Subword Vocabularies and Tokenizing Bytes with Spiking Networks

**Authors:** 
**Published:** 2026-11-28
**arXiv:** [2611.39140](https://arxiv.org/abs/2611.39140)
**Categories:** cs.NE
**Utility Score:** 0.87

## Abstract

Neuromorphic language models have recently garnered attention as a way to improve the efficiency of generative language modeling. These models require tokenization algorithms to convert incoming bytes to tokens; however, most use conventional software tokenizers to perform this task outside of the neuromorphic pipeline. In this work, we introduce SpikeToken, a tokenizer that uses spike dynamics to learn subword vocabularies and segment bytes into tokens. During learning, local synaptic plasticity tracks the frequency of adjacent token pairs. The synaptic strengths determine how pairs are merged into token neurons. During inference, the frozen recurrent network performs spike-based tokenization using these learned synaptic routes. Evaluation on $\sim$1 MB of English-Spanish training text shows that SpikeToken shared 65,502 of 65,536 token spellings (99.95%) with standard byte-pair encoding (BPE). On all eight vocabulary sizes from 512 to 65,536, SpikeToken reconstructed all 596 held-out documents in our test corpus, byte for byte. We also verified that SpikeToken performs inference tokenization in Lava's Loihi 2 simulator, the SpiNNaker2 SDK simulator, and on a physical Teensy 4.0 board running the Lacuna C runtime. Overall, tokenization is a critical component of language modeling and SpikeToken narrows the gap towards an end-to-end neuromorphic solution. However, we emphasize that current neuromorphic hardware is insufficient for practical-scale language modeling, with or wi

## Key Contributions

- SpikeToken: local synaptic plasticity tracks adjacent-pair frequency to learn subword vocabularies; frozen SNN tokenizes bytes on-device for neuromorphic LMs
- Published 2026-11-28

## Activation

spiketoken, learning, subword, vocabularies, and, tokenizing, utility-0.87
