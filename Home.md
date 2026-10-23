# KOReader X-Ray Plugin

This plugin brings Kindle-style X-Ray features to KOReader. It uses AI to track characters, build plot timelines, and provide historical context while you read.

![Main Menu](img/menu_main.png)

## What it does

- **AI-Powered Insights**: Supports Google Gemini, OpenAI, **DeepSeek**, **Claude**, and **Custom API** providers (like OpenRouter).
- **Phone & PC Quick Setup**: Set API keys in seconds via QR code scanning or web browser with end-to-end zero-knowledge encryption, completely eliminating on-screen e-ink typing.
- **Character Tracking & Story Arcs**: View bios, roles, and occupations. Track how characters and lore evolve across chapters with the interactive **Story Arc** progression viewer. Supports manual or automated **Merging Duplicates** with AI suggestions and consolidated summaries.
- **Glossary & Terminology**: Tracks special terms, items, factions, or concepts unique to the book's world (such as magic systems or sci-fi jargon).
- **Series Context & Series Manager**: Automatically detects books in a series (Book 2+) and fetches a recap of previous books to populate characters, locations, terms, and timeline data. Organize rosters, edit volume metadata, and support fractional indices (e.g. novellas numbered #1.5) with the built-in **Manage Series** tool.
- **Customizable Detail & Font Scaling**: Choose between short, default, or deep AI descriptions, and adjust popup font sizes to match your reading preferences.
- **Linked Entries**: Automatically connect related characters and locations through smart cross-referencing.
- **Plot Timeline**: Keeps track of major events chapter by chapter.
- **Historical Context**: Pulls real-world info for historical figures and locations.
- **Mention Scanning**: Find every occurrence of a character or location throughout the book for quick navigation, complete with page numbers and context snippets.
- **Spoiler Protection & Prefetch Horizon**: "Spoiler-free" mode guarantees future twists aren't revealed. Enable the **Offline Prefetch Horizon** to pre-generate upcoming chapters (1–5 chapters ahead) or pre-generate the whole book while keeping future secrets completely shielded until you reach them.
- **Auto Fetching & Clean Rebuild**: Automatically fetches data in the background when you get to a new chapter, with an option to perform a clean data rebuild at any time.
- **X-Ray Mode, Direct Open & Inline Fetching**: Get instant lookups via inline footnote-style popups or traditional cards; enable **Auto-Popup on Highlight** for immediate lookup when selecting known entities; missing entries can be fetched on-the-fly.
- **Unit Conversion**: Automatically scans books for measurements (length, weight/mass, temperature, volume, speed, area) with instant cache restore, Cyrillic/written numbers recognition, and displays metric or imperial conversions in inline tooltips.
- **Images & Maps Gallery**: Browse illustrations, maps, and schematics in Mosaic, Grid, or List views. Features full-screen zoom, 360° rotation, color inversion for dark maps, background minimization, and cross-book series reference maps.
- **Offline First**: You only need internet to fetch the data initially. After that, everything is saved locally.
- **Multilingual**: Works in 19 languages, including English, German, French, Spanish, Brazilian Portuguese, Russian, Ukrainian, Turkish, Simplified Chinese, Dutch, Hungarian, Polish, Indonesian, Arabic, Italian, Serbian, Japanese, **Slovak**, and **Czech** (featuring declension-aware name matching).

## Navigation

- **[Get Started](1.-Get-Started)**: How to install it and set up your API keys.
- **[API Key Setup Options](2.-API-Key-Setup-Options)**: Comprehensive guide to all 5 methods of entering API keys (Phone/PC, QR code, Wi-Fi, text file drop, and on-screen).
- **[Core Content & Features](3.-Core-Features)**: A look at Characters, Story Arcs, Timeline, Glossary, Series recap & Series Manager, and Images & Maps.
- **[Lookups & Navigation](4.-Lookups-&-Navigation)**: In-text lookups, Direct Open auto-popups, footnote popup UI, font scaling, gestures, hardware keys, and Mention scanning.
- **[Data Management & Settings](5.-Data-Management)**: Merging duplicates, Manage Series, verbosity settings, and language localization.
- **[AI Providers & Models](6.-AI-Providers-&-Models)**: Details on supported APIs, models (including GPT-6 Luna), and reasoning effort.
- **[Spoiler Protection](7.-Spoiler-Protection)**: How the plugin keeps you safe from spoilers, offline prefetch horizons, and extraction guardrails.
- **[Fetching Data](8.-Fetching)**: Guide to initial fetching, full-book pre-generation, background auto-updates, targeted fetching, and clean rebuilds.
- **[Advanced Configuration & Maintenance](Advanced-Usage)**: Custom endpoints, config files, formats, logs, and maintenance tools.
- **[Community User Patches](User-Patches)**: Add-ons and KOReader user patches (e.g., Entity Footnotes in-text underlines).

---

If you run into any issues or have ideas for new features, feel free to open an issue on [GitHub](https://github.com/ultimatejimmy/koreader-xray-plugin/issues).
