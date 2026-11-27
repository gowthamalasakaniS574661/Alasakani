# Portfolio guide and optional open-model chat

The portfolio's five main pages load `portfolio-chatbot.js` and its scoped stylesheet. The instant guide answers from curated, public facts in `portfolio-knowledge.json` and links to the portfolio sources. Unknown or unpublished personal/employment details are not invented.

Visitors may opt into **Qwen2.5-0.5B-Instruct-q4f32_1-MLC** through WebLLM **0.2.89**. This is an actual browser model, not a hosted API or a keyword response labeled as AI. The small model runs in a module Web Worker through WebGPU, with a 2048-token context and bounded output. Initial public model/runtime downloads are approximately 300–400 MB, with roughly 1 GB graphics memory needed. Downloads start only after Load local AI. Unsupported devices retain the instant guide. No API key or extra VPS is required.

Runtime modules are pinned to the official package version through the CDN integration documented by WebLLM. Model assets come from the official MLC model repository. The Qwen base model uses Apache 2.0. Public model files may remain in the visitor's browser cache. Stop AI terminates the worker, and idle AI pauses after five minutes. Clear chat removes the displayed conversation and resets the model context. Page unload terminates the worker.

Questions and generated answers are not posted to a backend or persisted by the widget. User/model output is rendered as text; source links come from allowlisted internal portfolio pages. AI answers can be inaccurate, so linked sources and expandable source excerpts remain available. The model has no tools, browsing or account access.

Validation included a real browser model load and generation against the Indegene source, instant project answers and source links, keyboard-accessible controls, and actual iframe viewport checks at 320/390/768 px. The 320 px chat panel stayed within the viewport. AgroAI's four main screens were also checked at 320 px without horizontal overflow.

Maintain the curated facts when the profile changes. Do not add credentials, private records, unsupported claims or confidential employment information. Generated model weights are downloaded by each visitor; they are not committed into this repository.

References:
- https://webllm.mlc.ai/docs/user/get_started.html
- https://webllm.mlc.ai/docs/user/basic_usage.html
- https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
- https://huggingface.co/mlc-ai/Qwen2.5-0.5B-Instruct-q4f32_1-MLC
