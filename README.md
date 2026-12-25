# `AiRL` - Artificial Intelligence Restrictions License

**`AiRL`** (Artificial Intelligence Restrictions License) is a source-available license designed to restrict the use of covered works by artificial intelligence systems. It establishes restrictions on AI crawling, data collection, training, fine-tuning, AI-assisted development, and other AI-related activities.

It permits conventional human use, modification, and redistribution, subject to the terms of the license. It prohibits AI training, AI-assisted development, inference, evaluation, and related activities unless the copyright holder grants prior express written permission.

`AiRL-1.0` is **not an OSI-approved open-source license**.

[![License: AiRL-1.0](https://img.shields.io/badge/License-AiRL--1.0-red.svg)](./LICENSE)

---

## Motivation

Publicly available source code, documentation, and websites are routinely used in the development of large language models (LLMs) and other AI systems.

Several AI companies have publicly acknowledged using publicly available internet data, including source code from platforms such as GitHub, in the development of AI systems.

`AiRL` exists to give copyright holders a clear, explicit way to communicate that their work is **not licensed for AI training or AI-assisted use**. It preserves permissions for human developers while establishing restrictions on AI systems and AI-related activities.

---

## Key Goals

- Allow conventional human use, copying, modification, distribution, and commercial sale of the work, subject to the license terms.
- Prohibit the use of covered works for training, fine-tuning, or improving any AI system.
- Prohibit AI-assisted coding, debugging, code review, analysis, retrieval-augmented generation (RAG), embedding creation, evaluation, and benchmarking without prior written permission.
- Prevent indirect or delegated AI use through third-party services, APIs, contractors, or other means.
- Require the retention of copyright and license notices, along with the flow-down of applicable license terms.

The complete legal terms are contained in the `LICENSE` file. This README is an informational summary only.

---

## AI Industry Context

Major AI developers have documented practices involving publicly available data and web crawling:

- **OpenAI**: Describes the use of publicly available internet information and source code in model development.  
  [How ChatGPT and foundation models are developed](https://openai.com/policies/how-chatgpt-and-our-foundation-models-are-developed/) · [Codex announcement](https://openai.com/index/openai-codex/) · [Crawlers](https://developers.openai.com/api/docs/bots)

- **Anthropic**: Provides transparency materials and crawler documentation.  
  [Transparency Hub](https://www.anthropic.com/transparency) · [Web crawling information](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)

- **Google**: Offers controls such as Google-Extended for managing generative AI use of web content.  
  [Google-Extended](https://developers.google.com/crawling/docs/google-extended) · [Generative AI content controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)

- **Perplexity**: Documents its crawlers and distinguishes search crawling from other AI-related activities.  
  [Crawlers documentation](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)

These disclosures illustrate why some copyright holders choose to establish explicit restrictions on AI-related uses rather than relying solely on the fact that their work is publicly accessible.

---

## Badge

Add this badge to your README:

```markdown
[![License: AiRL-1.0](https://img.shields.io/badge/License-AiRL--1.0-red.svg)](./LICENSE)
