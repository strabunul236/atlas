# NuggetRAG

NuggetRAG will answer developer questions about AI tools like LangChain, using their docs and code, and show where each answer came from.

The main question I want to answer is which search method finds the most useful pages. I'm comparing keyword search, embedding search and a mix of the 2, each with and without a reranker.

To score them I'm using the LangChain part of [FreshStack](https://arxiv.org/abs/2504.13128), which has 203 real Stack Overflow questions and about 49,500 chunks of docs and code. Every answer in it is split into key facts, called nuggets, so I can count how many of them each method finds.

I just started this, so there is no working code and no results yet.

## Setup

You need [uv](https://docs.astral.sh/uv/).

```
uv sync
```

## Data

FreshStack is by Thakur et al. (2025), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
