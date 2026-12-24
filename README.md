
# MITNAI License

### MIT + No Independent AI Use

**MITNAI-1.0** is a custom, source-available software license
developed by **AzimuthalLLC**. It preserves broad permissions
for conventional software use, modification, and redistribution
while restricting specified independent AI-related uses by
designated organizations.

[![License: MITNAI-1.0](https://img.shields.io/badge/License-MITNAI--1.0-red.svg)](./LICENSE)

## Why MITNAI?

Publicly available software, documentation, and other online
materials can be collected and used in the development of
artificial intelligence systems.

AI developers have publicly described using publicly available
internet information, datasets, and source code in model
development. These practices raise questions about how
developers can communicate restrictions on the use of their work.

MITNAI provides a licensing framework intended to address
these concerns while preserving conventional software-use rights.

MITNAI is intended to:

- Permit conventional use, modification, and redistribution.
- Restrict specified AI-related uses, including model training,
  development, evaluation, and benchmarking.
- Allow independent developers to use AI services under
  the conditions established in Section 2(c).
- Restrict independent use by organizations expressly
  identified as Excluded Parties.
- Establish conditions for redistribution, derivative works,
  and written exceptions granted by the Copyright Holder.

## Why AI-Related Restrictions?

Several AI developers have publicly disclosed information
about the data used to develop their models.

The following resources provide examples of those disclosures:

### OpenAI

- [How ChatGPT and Our Foundation Models Are Developed](https://openai.com/policies/how-chatgpt-and-our-foundation-models-are-developed/)
- [Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots)

OpenAI describes using publicly available internet information
in model development. Its GPTBot crawler may collect website
content for potential use in training foundation models.

### Anthropic (Claude)

- [Anthropic Transparency Hub](https://www.anthropic.com/transparency)
- [How Anthropic Crawls the Web](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)

Anthropic describes using publicly available web content
and other sources in model development. ClaudeBot is used
to collect web content that may contribute to model training.

### Google (Gemini)

- [Google-Extended Documentation](https://developers.google.com/crawling/docs/google-extended)
- [Generative AI Content Controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)

Google provides website owners with controls for managing
whether crawled content may be used to train and ground
certain generative AI products.

### Perplexity

- [Perplexity Crawlers Documentation](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)

Perplexity documents separate crawlers for search indexing
and user-directed requests. Its PerplexityBot is described
as a search crawler, not a crawler for foundation-model training.

### DeepSeek

- [DeepSeek Official Website](https://www.deepseek.com/)

MITNAI expressly identifies DeepSeek as an Excluded Party.
However, website owners should verify crawler identities
rather than assume an undocumented bot name or user-agent.

### Important distinction

These disclosures demonstrate that publicly available
internet content and source code can be used in AI development.

They do not establish that any particular MITNAI-licensed
repository was included in a specific model's training data.

MITNAI is intended to make the Copyright Holder's licensing
conditions explicit rather than assume that public availability
automatically grants unrestricted permission for every use.

## Install MITNAI

You can install MITNAI into an existing GitHub repository
using the following script.

Run it from the root directory of your local repository.
It downloads the official license, automatically inserts
the current year, and asks for the copyright holder.

Save the script as `install-mitnai.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

LICENSE_URL="https://raw.githubusercontent.com/azimuthalLLC/mitnai/main/LICENSE"
YEAR="$(date +%Y)"
REPO_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"

cd "$REPO_ROOT"

if [ -e LICENSE ]; then
    echo "A LICENSE file already exists."
    echo "Nothing was changed."
    exit 1
fi

DEFAULT_HOLDER="$(git config user.name || true)"

read -r -p "Copyright holder [${DEFAULT_HOLDER}]: " HOLDER
HOLDER="${HOLDER:-$DEFAULT_HOLDER}"

if [ -z "$HOLDER" ]; then
    echo "A copyright holder is required."
    exit 1
fi

TEMP_FILE="$(mktemp)"
trap 'rm -f "$TEMP_FILE"' EXIT

echo "Downloading MITNAI-1.0..."

curl -fsSL "$LICENSE_URL" -o "$TEMP_FILE"

python3 - "$TEMP_FILE" "$YEAR" "$HOLDER" <<'PY'
import pathlib
import re
import sys

path = pathlib.Path(sys.argv[1])
year = sys.argv[2]
holder = sys.argv[3]

text = path.read_text(encoding="utf-8")

pattern = r"^Copyright \(c\) \d{4} AzimuthalLLC$"
replacement = f"Copyright (c) {year} {holder}"

updated, count = re.subn(
    pattern,
    lambda _: replacement,
    text,
    count=1,
    flags=re.MULTILINE
)

if count != 1:
    raise SystemExit(
        "Could not find the expected copyright line. "
        "No LICENSE file was created."
    )

pathlib.Path("LICENSE").write_text(
    updated,
    encoding="utf-8"
)
PY

echo ""
echo "MITNAI-1.0 installed successfully."
echo "Copyright: $YEAR $HOLDER"
echo "File created: LICENSE"
echo ""
echo "Review the license before committing it."
```

Run the installer:

```bash
chmod +x install-mitnai.sh
./install-mitnai.sh
```

Then commit the license to GitHub:

```bash
git add LICENSE
git commit -m "Add MITNAI-1.0 license"
git push
```

**Note:** The installer assumes the official license retains
the expected AzimuthalLLC copyright line. Review the resulting
LICENSE file before publishing. It does not change the
repository's GitHub license metadata automatically.

## Prevent AI Crawlers from Accessing Your Website

Website owners can use `robots.txt` to communicate crawling
preferences to automated bots.

Create a file named `robots.txt` in your website's root
directory:

`https://example.com/robots.txt`

The following example blocks several documented AI crawlers
and AI search fetchers:

```text
# OpenAI
User-agent: GPTBot
Disallow: /

User-agent: OAI-SearchBot
Disallow: /

# Anthropic (Claude)
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: Claude-User
Disallow: /

# Google
User-agent: Google-Extended
Disallow: /

# Perplexity
User-agent: PerplexityBot
Disallow: /

User-agent: Perplexity-User
Disallow: /
```

### Important robots.txt considerations

- `GPTBot` is associated with potential OpenAI model-training
  data collection.
- `OAI-SearchBot` is used for ChatGPT search visibility.
- `ClaudeBot` is associated with potential Anthropic training
  data collection.
- `Claude-SearchBot` and `Claude-User` serve search and
  user-directed retrieval functions.
- `Google-Extended` controls certain Google generative AI
  training and grounding uses.
- `PerplexityBot` is a search crawler, not a foundation-model
  training crawler according to Perplexity's documentation.
- `Perplexity-User` handles user-directed requests and may
  not follow robots.txt restrictions.

Blocking search crawlers can reduce visibility in AI-powered
search products.

**robots.txt is a request, not an access-control mechanism.**
It does not prevent malicious crawlers, scrapers, or other
systems from ignoring the rules. It also cannot guarantee
removal of content previously collected.

Apply the rules separately to every domain and subdomain
you want to restrict.

## Publish an AI Usage Policy with llms.txt

You can also publish an `llms.txt` file in your website's
root directory.

`llms.txt` is a proposed convention for communicating
website information and preferences to language models
and AI tools. It is not a substitute for robots.txt and
does not guarantee that AI systems will follow its contents.

Create a file named `llms.txt`:

```text
# Website AI Usage Policy

> This website and its content are subject to the
> applicable copyright notices and licensing terms.

## AI Usage Restrictions

The website owner does not grant permission for the
independent use of copyrighted website content for:

- AI model training or pretraining.
- Fine-tuning or post-training.
- Model distillation or reinforcement learning.
- AI evaluation and benchmarking.
- Dataset creation or synthetic data generation.
- Independent commercial exploitation of website content.

## Crawling Preferences

Automated AI crawlers should respect the website's
robots.txt directives.

Website owners may identify individual crawlers and
set additional restrictions in robots.txt.

## Licensing

Where applicable, software and other licensed materials
are distributed under the MITNAI-1.0 License.

See:
https://github.com/azimuthalLLC/mitnai/blob/main/LICENSE

## Copyright

Copyright (c) [YEAR] [COPYRIGHT HOLDER].

All rights reserved except where permission is
expressly granted by an applicable license.
```

Replace `[YEAR]` and `[COPYRIGHT HOLDER]` with the
appropriate information for your website.

### robots.txt vs. llms.txt

| File | Purpose |
|---|---|
| `robots.txt` | Communicates crawler access preferences. |
| `llms.txt` | Communicates information and preferences to AI tools. |
| `LICENSE` | Defines legal permissions and restrictions. |

For meaningful protection, use an appropriate license,
crawler controls, and technical access restrictions together.

## Project Status

MITNAI-1.0 is a **custom, source-available license**.

It is not the standard MIT License and is not an
OSI-approved open-source license. Its additional
restrictions distinguish it from conventional
permissive open-source licenses.

The complete [LICENSE](./LICENSE) file contains
the authoritative terms and conditions.

The English license text controls. This README is
an informational summary and does not independently
grant permissions or impose additional restrictions.

## Applying MITNAI to a Project

1. Place the complete [LICENSE](./LICENSE) file
   in the project's root directory.
2. Update the copyright notice.
3. Preserve required copyright and license notices
   in copies and substantial portions of the Work.
4. Add the MITNAI badge to the project's README.md

```
[![License: MITNAI-1.0](https://img.shields.io/badge/License-MITNAI--1.0-red.svg)](./LICENSE)
```

5. Ensure contributors and redistributors understand
   the applicable restrictions.
6. Consider obtaining qualified legal advice before
   adopting the license for commercial use.

## License

Copyright (c) 2026 AzimuthalLLC.

This project is distributed under **MITNAI-1.0**.

See [LICENSE](./LICENSE) for the complete terms
and conditions.

For license information and project updates, visit
the [MITNAI repository](https://github.com/azimuthalLLC/mitnai).
```
