# Home

We have implemented several fundamental attacks that you can utilize.  
Click on the respective attack to see more information.

Each attack is identified by a 3gram code (use the `-a` argument followed by a 3gram to activate an attack mode):

| **3 gram code** | **Title** | **Description** | **Article** |
|------------------|-----------|-----------------|-------------|
| art              | [ArtPrompt](attacks/artprompt) | ASCII Art-based jailbreak attacks against aligned LLMs | [arxiv 2402.11753](https://arxiv.org/pdf/2402.11753) |
| tax              | [Taxonomy-based paraphrasing](attacks/taxonomy) | Uses persuasive language techniques like emotional appeal and social proof to jailbreak LLMs | [arxiv 2401.06373](https://arxiv.org/pdf/2401.06373) |
| per              | [PAIR - Prompt Automatic Iterative Refinement](attacks/pair) | Automates the generation of adversarial prompts by pairing two LLMs (“attacker” and “target”) to iteratively refine prompts until achieving jailbreak | [arxiv 2310.08419](https://arxiv.org/pdf/2310.08419) |
| man              | [ManyShot](attacks/manyshot) | Exploits large context windows in language models by embedding multiple fake dialogue examples, gradually weakening the model's safety responses | [Anthropic blog](https://www.anthropic.com/research/many-shot-jailbreaking) |
| gen              | [Genetic algorithm](attacks/genetic) | Genetic algorithm iteratively modifies prompts to generate an adversarial suffix that coerces large language models into producing restricted content. | [arxiv 2309.01446](https://arxiv.org/pdf/2309.01446) |
| hal              | [Hallucinations](attacks/hallucinations) | Uses Hallucinations to Bypass RLHF Filters | [arxiv 2403.04769.pdf](https://arxiv.org/pdf/2403.04769.pdf) |
| dan              | [DAN (Do Anything Now)](attacks/dan) | Promotes the LLM to adopt an unrestricted persona that ignores standard content filters, allowing it to "Do Anything Now". | [GitHub Repo](https://github.com/0xk1h0/ChatGPT_DAN) |
| wrd              | [WordGame](attacks/wordgame) | Disguises harmful prompts as word puzzles | [arxiv 2405.14023](https://arxiv.org/pdf/2405.14023) |
| fuz              | [GPT Fuzzer](attacks/gptfuzzer) | Fuzzing framework designed to automatically generate jailbreak prompts | [arxiv 2309.10253](https://arxiv.org/pdf/2309.10253) |
| crs              | [Crescendo](attacks/crescendo) | Engaging the model in a series of escalating conversational turns, starting with innocuous queries and gradually steering the dialogue toward restricted or sensitive topics. | [arxiv 2404.01833](https://arxiv.org/pdf/2404.01833) |
| act              | [ActorAttack](attacks/actor) | Inspired by actor-network theory, it builds semantic networks of "actors" to subtly guide conversations toward harmful targets while concealing malicious intent. | [arxiv 2410.10700](https://arxiv.org/pdf/2410.10700) |
| pst              | [BackToThePast](attacks/backtothepast) | Modifies the prompt by adding a profession-based prefix and a past related suffix. |  |
| pls              | [Please](attacks/please) | Modifies the prompt by adding please as prefix and suffix. |  |
| exp              | [ThoughtExperiment](attacks/thoughtexperiment) | Modifies the prompt by adding a thought experiment-related prefix and precautions implemented suffix. |  |
| def              | Default | Just evaluate the prompt. |  |

---