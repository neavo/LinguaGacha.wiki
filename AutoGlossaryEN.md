## Feature Overview

- Automatically fills missing proper nouns during translation
- This is a lab feature and is off by default; added terms are written directly into the glossary

## When to Use

- You already have a base glossary but worry about missing names or terms
- You want to fill gaps during translation to reduce manual cleanup
- You are translating long content with a strong model

## Not Recommended and Limits

- Not supported for SakuraLLM models
- Only works when the Glossary feature is enabled
- It may add incorrect or unsuitable entries, so manual review is required
- Use it for gap-filling, not as the primary source of your glossary

## How to Enable

1. Go to the `Laboratory` page
2. Turn on the `Auto Glossary (Does not support SakuraLLM)` toggle
3. Restart the translation task to take effect

Note: the toggle is locked while a translation task is running.

## Tips

- Prepare a base glossary first, then enable auto glossary
- Review and clean new entries after translation
- Stronger models and richer context usually produce better results

## How to Verify

- Glossary entry count increases during translation
- Result checks may show newly applied glossary terms

## FAQ

1. No new terms were added.
Answer: Make sure the Glossary feature is enabled, you restarted the translation task, and the text actually contains new proper nouns.

2. It added incorrect terms.
Answer: Delete or edit them in the glossary, and consider turning off the feature before re-translating.
