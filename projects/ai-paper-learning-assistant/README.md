# AI Paper Learning Assistant

I’m building this tool as part of my MSc research to help graduate students read papers critically in English and Korean. It starts with a question I want to answer in my own reading: *Where in the paper can I check this claim, and how much does the evidence actually tell me?*

## Planned reading workflow

1. **Get oriented.** Upload a paper and read a short overview of its research question, methods, and main results.
2. **Check a claim.** Choose a finding and see the passage or table that supports it. Read the explanation in English or Korean alongside the original wording.
3. **Decide what remains open.** Review the limitations the authors report, then explore a follow-up question. The tool will label its own suggested questions separately from the authors’ conclusions.

## How I plan to use Grok

The first feature I plan to test with Grok is tracing one claim to its evidence. Given a claim and the relevant pages, Grok will be asked to identify the supporting passage or table, cite its location, and explain how the study design affects the interpretation. If it cannot locate support in those pages, it should say so and leave the citation empty.

For example, a paper might report that students who used a study tool scored higher. If students chose whether to use it, Grok should point to that detail in the methods and explain why the score difference alone cannot establish that the tool caused the improvement.

## How I’ll evaluate it

I’ll use papers I’ve annotated myself to check three things:

- **Evidence.** Does the cited passage or table support the specific claim?
- **Numbers.** Do values, units, and comparison groups match the paper?
- **Language.** If the authors write “may improve,” does the Korean explanation preserve that uncertainty?

My first milestone is a worked example for one paper that a reader can check against the original, claim by claim.
