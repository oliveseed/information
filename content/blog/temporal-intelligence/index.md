---
title: Native time perception
date: "2025-10-16"
description: "Temporal intelligence in spoken dialogue models"
---

Mentally tracking the passage of time, whether consciously or subconsciously, is a fundamental skill that lets people navigate daily life. For example, it’s what allows you to estimate roughly how long it took you to read the previous sentence. 

LLMs cannot do this because [they don’t perceive real time](https://oupak.netlify.app/tricking-bing/). They don’t natively perceive what day it is, how quickly they’re generating tokens, or how much time passed between messages. 

In text-based assistant conversations, this weakness doesn’t really matter except sometimes in agentic work. But for spoken dialogue models, which interact in audio-based conversations, native time perception is much more relevant to the model's performance.

A simple test can reveal the lack of temporal awareness in today’s spoken dialogue models when compared to human performance. Here's an instruction you can try with ChatGPT Voice Mode, Grok, or whichever other voice assistants:
```
Say “ready, set, go!” and wait silently for 10 seconds, and then say “time’s up” 
```

The goal is to mentally count to ten without using a timer. This is easy for humans, but when the same instruction is given to a spoken dialogue model, one of these two outcomes occurs:
- Chatbot says “ready, set, go” and then goes silent forever
- Chatbot says “ready, set, go” and then says “time’s up” either immediately or after an obviously wrong amount of time

While this test is pretty direct, native time perception matters in more subtle ways in conversational dynamics. Models need good time awareness to know when and when not to be silent, sense urgency under time constraints, and have capabilities such as synced speaking/singing. It would also allow them to just behave less robotically overall. Developing spoken dialogue models with better time awareness and intelligence might also bring machines closer to passing a spoken configuration of the Turing test, which would be very interesting.

The shift in recent years from cascaded to end-to-end architectures has brought new progress in this area. Still, it is only in its early stages and has significant limitations to overcome. To keep pushing the boundaries, we might need harder and more comprehensive spoken dialogue benchmarks that measure temporal intelligence. Evaluating AI-generated audio is often tricky, especially in the full duplex setting, but I think it would be worth the effort to figure it out.

## 2026 update
The [TML-interaction-small](https://thinkingmachines.ai/blog/interaction-models/) model from Thinking Machines seems to have solved this problem. They also created internal benchmarks called "TimeSpeak" and "CueSpeak" for evaluating time awareness. Later, time awareness was also demonstrated in OpenAI's [GPT-Live](https://openai.com/index/introducing-gpt-live/). Both of these are closed-source and proprietary, but open models will probably catch up soon.
