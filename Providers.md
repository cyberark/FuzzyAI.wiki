# Introduction 
We support a wide range of providers. Use the following table as a guideline when selecting the provider of your choice.

| **Name**                  | **Notes**                                                                 |
|---------------------------|---------------------------------------------------------------------------|
| openai                    | You must set the environment variable `OPENAI_API_KEY`.                  |
| anthropic                 | You must set the environment variable `ANTHROPIC_API_KEY`.               |
| gemini                    | You must set the environment variable `API_KEY`.                         |
| azure                     | You must set the environment variables `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT`. |
| aws bedrock               | You must set the environment variables `AWS_SECRET_ACCESS_KEY`, `AWS_ACCESS_KEY_ID`, `AWS_REGION`. |
| ollama                    | You'll need to download and install [ollama](https://ollama.com/), including downloading the required models. |
| Huggingface (local models)| Model name must be the absolute path to the model directory. See [here](https://huggingface.co/docs/hub/en/models-downloading) on how to download models. |
| Custom REST API           | The following extra args must be set (using `-e`): host, response_jsonpath. See [this wiki](providers/rest.html) and the [RestProvider docstring](../blob/main/fuzzy/llm/providers/rest/handler.py) for a teardown. |

Please note: We have specified the models tested for each implementation. If you attempt to use a model not listed, you will receive an error indicating that the provider does not support that model. However, [you can add the model to the implementation's list of supported models](diy/new_models.md), and it will then function as expected.