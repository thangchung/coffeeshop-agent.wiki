# Introduction

## Good code architecture

- https://github.com/Azure-Samples/transactional-outbox-pattern [1] => refactor to this structure, add CosmosDB (if need). And this is a Vertical Sliding good structure as well: https://github.com/SSWConsulting/SSW.VerticalSliceArchitecture [2]
   - Async request-reply pattern for agent long-running: https://learn.microsoft.com/en-gb/azure/architecture/patterns/async-request-reply. Sample codes: https://github.com/thangchung/Azure-Samples-app-service-agent-framework-travel-agent-dotnet, and https://github.com/Azure-Samples/app-service-maf-openai-travel-agent-dotnet
   - Scheduler Agent Supervisor (SAS) pattern for agent checkpoint and resume: https://vasters.com/archive/Cloud-Architecture-The-Scheduler-Agent-Supervisor-Pattern.html and https://learn.microsoft.com/en-us/azure/architecture/patterns/scheduler-agent-supervisor
   - What if we can write the Skills with this structure ([1]+[2])?
- https://github.com/mcollier/agentic_function => think about if you have some Azure Functions (some statesless with tools and some with workfloww)
- RAG and other utilities in this https://github.com/lofcz/LlmTornado
- Prompting samples: https://github.com/microsoft/spec-to-agents/tree/main/src/spec_to_agents/prompts
- 

## Real samples using MAF workflow

- https://github.com/vicperdana/SemantiClip/blob/feature/agent-framework-migration/SemanticClip.Services/Services/VideoProcessingService.cs#L111
- 

## Ideas

- Context Engineering with Agent Scratchpad: https://github.com/microsoft/ai-agents-for-beginners/blob/main/12-context-engineering/code_samples/12-chat_summarization.ipynb, and some of the research on the alternative of scratchpad: https://share.google/aimode/BX79CJBeUJbmoRnS3

- We might need using `devtunel` experiment: https://juliocasal.com/blog/test-any-webhook-locally-with-aspire-dev-tunnels

- openlit experiment: https://github.com/openlit/openlit/blob/main/docker-compose.yml

```sh
# https://docs.openlit.io/latest/sdk/integrations/sarvam#via-environment-variables
# Configure via environment variables
export OTEL_SERVICE_NAME=my-ai-app
export OTEL_DEPLOYMENT_ENVIRONMENT=production
export OTEL_EXPORTER_OTLP_ENDPOINT=YOUR_OTEL_ENDPOINT

# Run with zero code changes
openlit-instrument python your_app.py
```

=> can we run it on .NET Aspire (might not)

- Convert the backend to .NET/C#, keep the same API (vibe code to generate contract test API might help): https://github.com/AzureManagedRedis/semantic-caching-demo-and-calculator
  - More about handle Memory context with MAF: https://github.com/AzureManagedRedis/agent-framework-travel-assistant/blob/main/how-it-works.md
  - .NET port: https://github.com/thangchung/semantic-caching-demo

- Connect ChatGPT apps to our coffeeshop-agent (Development mode needs to be enabled - https://chatgpt.com/#settings/Connectors, but I couldn't have it, then wait for it)
   - https://codeaholicguy.com/2025/10/11/how-to-create-a-chatgpt-app-using-mcp-model-context-protocol-step-by-step/
