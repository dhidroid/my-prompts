# Contributing

Thanks for helping improve this prompt library. Contributions can add a prompt, improve an existing one, or correct its organization and documentation.

## Before you contribute

- Search the prompt catalog and open issues for duplicates.
- For a substantial new prompt, open an issue first to discuss its use case and category.
- Do not include secrets, private data, or content you do not have the right to contribute.
- Keep prompts useful across AI tools when possible; call out tool-specific requirements when they are essential.

## Adding or updating a prompt

1. Put the prompt in the most relevant category under `prompts/`. Create a category only when it represents a distinct use case.
2. Use a short, descriptive, lowercase kebab-case filename ending in `.md`.
3. Give the prompt a clear title and explain its intended use. Keep placeholders obvious and tell users what to replace.
4. Make instructions specific, readable, and testable. For research prompts, require reliable sources and make uncertainty explicit.
5. Update `prompts/README.md` and the category links in the root `README.md` when adding a prompt or category.
6. Check Markdown links and spelling before submitting.

## Pull requests

Include the purpose of the change, the audience it serves, and any important tradeoffs. For prompt changes, describe a representative input and the kind of output the prompt is intended to produce. Do not include private or sensitive test data.

By submitting a contribution, you agree to make it available under this repository's MIT License.
