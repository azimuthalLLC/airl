# `AiRL`  Artificial Intelligence Restrictions License

**`AiRL`** (Artificial Intelligence Restrictions License) is a license designed to restrict the use of works by artificial intelligence systems for crawling, using your content as training material, and do anything to your own work.

It permits conventional human use, modification, and redistribution while prohibiting AI training, AI assisted development, inference, evaluation, and related activities unless the copyright holder grants prior express written permission.

`AiRL-1.0` is **not** an OSI approved open-source license.

[![License: AiRL-1.0](https://img.shields.io/badge/License-AiRL--1.0-red.svg)](./LICENSE)

---

## Motivation

Publicly available source code, documentation, and websites are routinely used in the development of large language models and other AI systems.

Several AI companies have publicly acknowledged training on publicly available internet data, including source code from platforms such as GitHub.

`AiRL` exists to give copyright holders a clear, explicit way to communicate that their work is **not** licensed for AI training or AI assisted use. It preserves broad permissions for human developers while imposing strict restrictions on AI systems and AI related activities.

---

## Key Goals

- Allow normal human use, copying, modification, distribution, and commercial sale of the work (subject to the license terms).
- Prohibit the use of the work for training, fine-tuning, or improving any AI system.
- Prohibit AI-assisted coding, debugging, code review, analysis, retrieval-augmented generation, embedding creation, evaluation, and benchmarking without prior written permission.
- Prevent indirect or delegated AI use through third-party services, APIs, contractors, or other means.
- Require retention of copyright and license notices and full flow-down of the license terms.

The complete legal terms are contained in the `LICENSE` file. This README is an informational summary only.

---

## AI Industry Context

Major AI developers have documented practices involving publicly available data:

- **OpenAI**  Describes use of publicly available internet information and source code in model development.  
  [How ChatGPT and foundation models are developed](https://openai.com/policies/how-chatgpt-and-our-foundation-models-are-developed/) · [Codex announcement](https://openai.com/index/openai-codex/) · [Crawlers](https://developers.openai.com/api/docs/bots)

- **Anthropic**  Provides transparency materials and crawler documentation.  
  [Transparency Hub](https://www.anthropic.com/transparency) · [Web crawling information](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)

- **Google**  Offers controls such as Google-Extended for managing generative AI use of web content.  
  [Google-Extended](https://developers.google.com/crawling/docs/google-extended) · [Generative AI content controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)

- **Perplexity**  Documents its crawlers and distinguishes search crawling from other AI activities.  
  [Crawlers documentation](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)

These disclosures illustrate why some copyright holders choose to place explicit contractual restrictions on AI related uses rather than relying solely on public availability.

---

## Badge

Add this badge to your README:
```
[![License: AiRL-1.0](https://img.shields.io/badge/License-AiRL--1.0-red.svg)](./LICENSE)
```
---

## Applying `AiRL` to a Project

1. Place the complete `LICENSE` file in the project root.
2. Update the copyright notice with the correct holder and year.
3. Retain all required copyright, license, and SPDX notices in copies and substantial portions of the work.
4. Add the AiRL badge to the project README.
5. Ensure contributors understand the AI restrictions.
6. Consider obtaining legal advice before adopting the license for commercial or organizational projects.

---

## Important Notes

- `AiRL-1.0` is a **source-available** license, not an open-source license under the OSI definition.
- Humans may exercise the permissions expressly granted, subject to the license conditions.
- Artificial intelligence systems are **not** granted permission to use covered works for the prohibited activities listed in the license.
- The English text of the `LICENSE` file is authoritative. This README does not grant additional rights or impose additional restrictions.
- Enforceability is subject to applicable law, including any statutory exceptions (such as text-and-data mining provisions in certain jurisdictions).

---

## License

Copyright (c) 2026 AzimuthalLLC.

This project is distributed under **`AiRL-1.0`**.  
See the [`LICENSE`](./LICENSE) file for the complete terms and conditions.

Repository: https://github.com/azimuthalLLC/airl
