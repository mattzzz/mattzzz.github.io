---
title: 'What I am building between now and June'
description: 'A public build log: a C++20 quant library, an LLM stack written from the papers, CUDA kernels and a low-latency inference engine.'
pubDate: 2026-12-01
---

I have spent more than twenty-five years building trading systems for banks and hedge funds, in C++, Python and whatever else the job needed. Sometimes that meant working around a bank's existing pricers, and sometimes it meant writing my own. I also hold an MSc in Data Science and AI. My dissertation applied deep neural networks and reinforcement learning to trading on order book data.

This project is seven months of sharpening all of that and going much deeper: into quantitative finance and pricing, into current AI, and into CUDA. This is all tied together by shared technologies, mathematics, algorithms and need for low-latency, high performance systems.

This blog is the log, and a place to write up anything interesting I find along the way.

## Two tracks

**A quant library in C++20.** `libqf` starts with day counts, compounding and payoffs. By May it should cover Black-Scholes, Monte Carlo on CPU and GPU, finite differences, rates and risk. Every number it produces gets checked three ways: by hand where that is possible, against a property that has to hold, and against QuantLib.

**The modern LLM stack, from the papers.** A tokenizer, a GPT, rotary embeddings, LoRA, quantisation and speculative decoding, each written from the paper and not imported. Alongside that, a ladder of CUDA kernels that climbs from vector add to attention.

Two larger projects sit on top of those:

- **A trading research agent** with a deterministic backtester and an evaluation harness, so I can say how often it is wrong.
- **A low-latency inference engine** in C++, measured the way trading systems are measured: p50, p99 and p99.9, under load.

Right now that means working through Karpathy's Zero to Hero, typing every line, and writing a binomial tree for `libqf`.

## The rules

- **Everything is public.** The code lives at [github.com/mattzzz](https://github.com/mattzzz).
- **Claims come with numbers.** Benchmarks, latency histograms and test tolerances, with enough detail to reproduce them.
- **Failures are part of the record.** If a fine-tune makes a model worse, the post will say so.
- **Some of this is relearning and some is new to me.** The posts will say which.

## Why

I started programming at nine, and I still want to know how the thing works underneath. Trading systems taught me to care about two things: tail latency, and being exactly right about a number. Both matter a great deal in machine learning systems at the moment, and I would like to work where they meet.

The first technical post will be on the CUDA kernels, early in the new year. I am based in Zurich. If you work on any of this, say hello.
