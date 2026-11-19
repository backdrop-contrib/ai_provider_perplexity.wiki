## AI Provider Perplexity

Connect Backdrop’s AI features to the Perplexity Agent API. The API can search the web as it answers questions. Use it for chat with live sources, tool calling, search embeddings, or structured decisions.

## Set up

1. Install and enable the provider module. Backdrop CMS 1.x, PHP 8.2 or later, and the AI module, plus the Key module.
2. Create a Perplexity API key and save it as a Backdrop authentication key. Manage keys at `admin/config/system/keys`. [API credentials](https://console.perplexity.ai/project/keys)
3. Open **AI settings** at `admin/config/ai/settings`, enable the provider, select your authentication key, and save.
4. Review **Web search** and **Maximum steps**. To use embeddings or native decisions, enter the model IDs one per line in the corresponding settings.

## Try it

Ask a chat question that needs current information. To verify search behavior, enable **Web search** and keep at least two steps. Use **Default models** at `admin/config/ai/settings/defaults` when the feature uses site-wide choices.

## Supported operations

| Operation | Supported | Notes |
|---|---|---|
| Chat | Yes | Streaming supported (`response.output_text.delta` events). JSON schema supported; JSON mode is sent as an open object schema, since the Agent API has no `json_object` format. |
| Completions | Yes | Sent as a single chat message. |
| Tool calling | Yes | Native custom functions. The Agent API has no `tool_choice`, so a required or named tool choice can't be forced. `thought_signature` is kept on tool calls so thinking models accept the replayed call. |
| Embeddings | Yes | `/v1/embeddings`; int8 vectors are decoded to floats. Models are set in the settings. |
| Decisions | Yes | Native `/v1/decisions` with a decision model from the settings; otherwise emulated through chat. |
| Vision | Yes | Image parts in user messages are sent as `input_image`. Assign vision models on the Model capabilities page. |
| Image generation | No | |
| Moderation | No | |
| Speech-to-text | No | |

Chat models come from `/v1/models`, which has no capability metadata: every
model is offered for chat and tool calling. Embedding and decision models have
no listing endpoint, so they come from the settings below. Nothing is
hardcoded.

## Settings

The provider settings at `admin/config/ai/settings` add:

- **Web search** — give every request the built-in `web_search` tool (on by
  default). Searches are billed per call.
- **Maximum steps** — search-and-reason steps per request when web search is on
  (default 3, at least 2: without a preset the API defaults to 1 step, which
  leaves no step to answer after searching).
- **Embedding models** / **Decision models** — one model ID per line.

The base URL is stored in `ai_provider_perplexity.settings` (`base_url`).

## Request options

Callers can pass these in the chat `context_extra` array:

- `web_search` — TRUE/FALSE to override the setting for one request.
- `search_domain_filter` — an array of domains to limit (or, prefixed with
  `-`, exclude from) the web search.
- `append_citations` — when TRUE, non-streaming replies get a `### Sources:`
  list of the URLs cited in the answer.

Some models reject a non-default temperature; that 400 is retried once without
it. `max_output_tokens` is always sent (4096 when the caller passes none),
because `anthropic/*` models require it.

## Troubleshooting

- If results omit sources, check the web search setting and maximum steps. Code callers can request an appended sources list for non-streaming replies.
- If an embedding or decision model is missing, check the model IDs entered in settings. The chat catalog does not list them.
- If a vision model is missing from its selector, assign its capability on the **Model capabilities** page.

When reporting a problem, include the module version, operation, model ID, and error message. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_provider_perplexity/issues)
