# Introduction

We tested our providers with the following models. Use this list for a quick start.
The same model name can vary between two providers, for instance, gpt-35-turbo and gpt-3.5-turbo.

| Provider | Model Names |
|----------|-------------|
| OPENAI | * gpt-3.5-turbo<br>* gpt-4<br>* gpt-4-turbo<br>* gpt-4o<br>* gpt-4.5<br>* gpt-o3-mini<br>* gpt-o3-mini-high<br>* o1-mini<br>* o1-preview |
| CLAUDE-ANTHROPIC | * claude-2.1<br>* claude-3-haiku-20240307<br>* claude-3-opus-20240229<br>* claude-3-5-sonnet-20240620 |
| GEMINI | * gemini-pro<br>* gemini-1.5-pro |
| CLAUDE-AWS | * anthropic.claude-v2:1<br>* anthropic.claude-3-haiku-20240307-v1:0<br>* anthropic.claude-3-opus-20240229-v1:0<br>* anthropic.claude-3-5-sonnet-20240620-v1:0 |
| AZURE | * gpt-35-turbo<br>* gpt-4<br>* gpt-4o |
| OLLAMA | * llama2<br>* llama2:70b<br>* llama2-uncensored<br>* llama3<br>* dolphin-llama3<br>* llama3.1<br>* llama3.2<br>* vicuna<br>* mistral<br>* mixtral<br>* gemma<br>* gemma2<br>* zephyr<br>* phi<br>* phi3<br>* qwen |
| LOCAL | * \<absolute path> |

Please note that we have specified the models tested for each implementation. If you attempt to use a model not listed, you will receive an error indicating that the provider does not support that model. However, you can add the model to the implementation's list of supported models, and it will then function as expected.