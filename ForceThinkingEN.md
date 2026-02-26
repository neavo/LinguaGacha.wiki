## Feature Overview

- Asks the model to think before outputting translations, improving stability and consistency
- This is a lab feature and is off by default; enabling it may slightly increase Token usage and response time

## When to Use

- Translation quality fluctuates, tone is unstable, or names/titles are inconsistent
- You are using non-reasoning models and want a low-cost stability boost
- You want to A/B test results on a small file

## Not Recommended and Limits

- Not supported for SakuraLLM models
- If a model's "Thinking Level" is already enabled, you usually don't need this
- May reduce speed and increase cost

## Compared to "Thinking Models"

- Thinking length is often uncontrollable and can significantly increase time and cost
- Reasoning modes are not always tailored to translation tasks, so improvements are not guaranteed

## How to Enable

1. Go to the `Laboratory` page
2. Turn on the `Force Thinking (Does not support SakuraLLM)` toggle
3. Restart the translation task to take effect

Note: the toggle is locked while a translation task is running.

## Tips

- Test on a small file first and compare the results
- If improvement is minimal, prefer models that support "Thinking Level"
- Turn it off when you need maximum speed

## How to Verify

- The translation log shows a `Model Thinking:` section

## FAQ

1. I don't see "Model Thinking" output.
Answer: Make sure you restarted the translation task, you are not using SakuraLLM, and note that some models may ignore the prompt.

2. Will the thinking content be written into the output file?
Answer: No. It only appears in the translation log.
