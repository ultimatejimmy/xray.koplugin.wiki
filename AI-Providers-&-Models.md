# AI Providers & Models

The plugin gives you a few options for the AI backend. You can swap between them based on what works best for you.

## Providers

### Google Gemini
This is the default and generally the best choice for most people:
- It has a generous free tier that is more than enough for regular reading.
- Models like `gemini-1.5-flash` are really fast at crunching through text.
- It can handle a huge amount of context at once, which is great for long books.

### OpenAI ChatGPT
If you already use the OpenAI API, you can plug in your key here:
- You can use models like `gpt-4o-mini` or `gpt-4o`.
- Just keep in mind that you need an API key with actual prepaid credits—a standard ChatGPT Plus subscription doesn't cover API usage.

## Primary and Secondary Models

Sometimes API requests fail, usually because of rate limits or temporary network issues. To handle this, the plugin lets you set a primary and secondary model.

If your primary model (like `gemini-1.5-flash`) fails, it'll automatically try the secondary model (like `gemini-1.5-flash-lite`) before giving up. 

[Screenshot Placeholder: AI Model Selection Menu]

## Dealing with Limits

If you ever see a **429 Quota Exceeded** error, it just means you've hit your provider's rate limit. Wait a minute or two and try again. If you're using Gemini's free tier, you should easily be able to process a few books a day without hitting hard caps.

You can manage your API keys and models under **Menu → X-Ray → Settings → AI Settings**.
