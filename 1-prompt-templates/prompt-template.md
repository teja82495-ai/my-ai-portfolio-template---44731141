# Prompt 01: <short title>

**Task:** what I wanted the AI to do

## Weak prompt (before)
```
paste the original prompt here
```

## Improved prompt (after)
```
ROLE:
TASK:
CONTEXT:
INSTRUCTIONS / CONSTRAINTS:
FORMAT / AUDIENCE / TONE:
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before |    3     |    4    |   3   |   4      |
| ChatGPT | after |     5     |    4   |    3  |    4     |
| Gemini | before |     3     |    4  |     3 |     4    |
| Gemini | after  |     4     |    4 |      4 |     4     |
| Claude | before |     4     |    5   |    5  |    5      |
| Claude | after  |     5      |   5    |   5  |    5      |
| Copilot | before |         |        |      |          |
| Copilot | after |          |        |      |          |

## Failure observed
Chatgpt:The weak prompt, "Explain about stock market," had several limitations. It did not specify a clear role, target audience, or background context. It lacked a word limit and proper formatting instructions. It did not mention the students' knowledge level or request simple explanations of financial terms. It also lacked restrictions on investment advice and stock recommendations, which could result in an unsuitable or overly complicated response.
Gemini:The weak prompt fails primarily due to extreme underspecification, causing the AI to produce a sprawling, jargon-heavy essay filled with complex terms like *IPOs*, *dividends*, and *liquidity* that overwhelm 18-year-old beginners, while often dropping real company tickers or drifting into subtle financial advice. Furthermore, lacking structural guardrails results in a dense wall of text instead of clearly isolated definitions, whereas even basic improved drafts risk under-generating when given only a maximum word limit or producing disconnected dictionary definitions until tighter constraints—like a strict 130–150 word band, a unified everyday analogy, and an explicit jargon blacklist—are introduced to enforce clarity and pedagogical flow.
Claude:When the weak prompt "Explain about stock market" was used, the response failed in several ways. It had no clear audience, so the language swung between textbook jargon and oversimplification, and terms such as IPO, dividend, Sensex and bull market were used without definitions, which would confuse a first-year student with no finance background. The answer was either too long and unstructured or too shallow, because no length or format was set, and it covered random topics (history, trading strategies, indices) instead of the core concepts of share, exchange, buyer and seller. It used no relatable analogy or example, such as a vegetable market or simple rupee figures, so the ideas stayed abstract. It also drifted toward investment-style advice, such as which stocks or strategies to consider, because no boundary was stated. Finally, the tone was inconsistent and the output was unpredictable from one run to the next, so it could not serve as reliable teaching material.
## Change made
Chatgpt:To overcome these failures, the improved prompt defined the role as a finance lecturer and specified first-year college students aged 18–19 as the target audience. Basic knowledge of percentages was added as background context. A word limit of 500 words was introduced to keep the explanation concise. Formatting instructions were added to present one introductory paragraph followed by four bullet points explaining shares, stock exchanges, buyers, and sellers. Simple language and a real-life example were requested to improve understanding. Finally, restrictions against investment advice and stock recommendations were included to keep the explanation educational and beginner-friendly.
Gemini:To transform the weak prompt into a classroom-ready instruction, a clear **lecturer role**, **18-to-19-year-old beginner audience context**, and a **130-to-150-word length band** were added to prevent both sprawling essays and overly brief summaries. A concrete **everyday analogy requirement** was introduced so that the opening three-sentence paragraph and the four structured bullet points (**Share**, **Exchange**, **Buyer**, and **Seller**) connect cohesively rather than reading like isolated dictionary entries. Finally, strict **negative constraints**—including an explicit jargon blacklist (*IPOs, dividends, liquidity*), a ban on real-world company tickers, and a rule against financial advice—were added alongside a warm, encouraging tone to guarantee a safe, jargon-free explanation.
Claude:To fix these failures, the prompt was rewritten using a structured format of role, task, context, constraints and format. A role (finance lecturer) was added to set the voice and teaching style, and the context defined the audience as 18 to 19 year olds who have never invested and know only basic percentages, which fixed the difficulty level. The task was narrowed from the open-ended "explain about stock market" to how the stock market works, with four named concepts (share, exchange, buyer and seller) so the content stays focused. Constraints were added to cap the response at 500 words, require every term to be explained in simple words, and forbid investment advice or stock recommendations, which prevented jargon, rambling and unsafe drift. Finally, the format was fixed as one short paragraph followed by four bullet points in a friendly, beginner-level tone, making the output consistent, easy to read and repeatable.

## Result after change
Improved / No change / Worse
Chatgpt:No change
Gemini:Improved
Claude:Improved
## Honest conclusion
Chatgpt:The overall performance was satisfactory. The AI successfully identified the limitations of the weak prompt and improved it by adding a clear role, task, context, constraints, audience, and formatting instructions. The final responses were relevant, easy to understand, and appropriate for first-year college students. The AI also responded positively to feedback and modified the presentation according to the required format. However, the initial response could have followed the expected structure more accurately. Overall, the improved prompt demonstrated how providing clear and specific instructions can enhance the quality, clarity, and usefulness of AI-generated responses.
Gemini:An objective review of this session would rate the performance at 7.5 out of 10, characterized by strong technical execution undermined by early alignment friction. In the initial turns, the AI misread ultra-brief instructions twice—first by executing the prompt instead of treating it as a template, and later by requesting a new topic rather than immediately iterating on the stock market example. However, once aligned, the output demonstrated strong prompt-engineering rigor by systematically upgrading the prompt with tight word bands, analogy threading, and explicit jargon blacklists, while cleanly distilling the failure analysis and change log into concise, single-paragraph summaries ready for documentation.
Claude:Claude's performance was satisfactory to good: the stock market explanation was accurate, pitched well for first-year students, and consistently structured around the role, task, context, constraints and format framework, and it handled ambiguous requests sensibly by stating its assumptions and noticing details like the missing closing backticks in the Prompt 01 file. However, the review identifies significant weaknesses in evidence and verification, since the "failures observed" paragraph described typical problems with vague prompts rather than ones actually observed by running the weak prompt, the "changes made" paragraph asserted untested outcomes, and the Python script was delivered without being executed or flagged as untested. It also guessed at unclear requests instead of asking a short clarifying question, and it padded some replies with unnecessary offers. The work is acceptable as a draft, but before submission the weak prompt should be run in a fresh session, the real failures recorded, the code tested, and the two paragraphs revised to match what was actually observed.