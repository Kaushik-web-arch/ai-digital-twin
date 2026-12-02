# AI Digital Twin

A conversational portfolio for Kaushik Santhosh. Visitors can ask about projects, skills and experience instead of searching through a résumé. Built as a collaborative academic mini-project using Python, Gradio and Gemini, with a separate local Ollama mode.

**Try asking:** “What problem does the AI Research Agent solve?” Then ask a follow-up about the trade-offs in that project. The Project Explorer can prefill an example question.

## Run locally

Use Python 3.12. From the repository root:

```bash
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Choose one provider and create a local `.env` before running `python app.py`. Open <http://127.0.0.1:7860>.

| Provider | Local setup |
| --- | --- |
| Gemini (default) | Set `GOOGLE_API_KEY`. The code defaults to `gemini-3.5-flash-lite`; set `GEMINI_MODEL` to override. On an initial HTTP 404 or 503 the code can retry with `gemini-flash-latest`. |
| Ollama | Start Ollama, run `ollama pull qwen3:4b`, and set `TWIN_PROVIDER=ollama`. No Gemini key is needed. Set `OLLAMA_MODEL` to use another installed model. Notification tools are unavailable in this mode. |

Do not commit `.env`. Sharing is off by default; only set `GRADIO_SHARE=true` if you intentionally want a temporary public URL. With Gemini, profile context and chat messages are sent to the provider.

## Where to look

- [app.py](app.py): Gradio interface, conversation history, provider routing and bounded Gemini function calling.
- [context.py](context.py): reads [the summary](summary.txt) and [the LinkedIn PDF](linkedin.pdf) into a single system prompt.
- [tools.py](tools.py): optional Pushover notifications for contact interest and unanswered questions; Gemini mode requires both `PUSHOVER_USER` and `PUSHOVER_TOKEN` to enable these tools.
- [styles.py](styles.py): UI styling, prompts and Project Explorer sections.

## How to verify

Start the UI, ask a question whose answer is in the profile, then ask about an achievement not in the source documents. Compare the replies against the files. Test notification delivery separately with permission and your own test contact details. A server launch alone does not verify model access, factual accuracy or delivery.

The app uses prompt context, not fine-tuning or retrieval-augmented generation. It does not index the profile in a vector database or keep conversation history across sessions. Models can still give unsupported answers.

See [LICENSE](LICENSE) for rights and reuse terms.
