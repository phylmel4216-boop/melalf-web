# Melalf Web

The same Melalf, in any browser: Windows, Mac, Linux, Chromebook, iPhone, iPad, Android, tablets.
One folder, no server, no build step. Your API keys and chats stay in your browser.

## What it does
- Chat with almost any AI key (Gemini, Claude, OpenAI, Mistral, Codestral, Groq, DeepSeek, OpenRouter, xAI, Together, Perplexity, Cerebras, Fireworks, Cohere, NVIDIA, Hugging Face, SambaNova, GitHub Models, or any OpenAI-compatible server).
- Developer mode: builds whole websites in one go, live preview, download as .zip, push to GitHub.
- Run ```js and ```html code blocks right in the chat.
- Screenshots: paste or attach a picture of an error and it reads it (uses a key that can see pictures).
- Voice: speak to it, hear the answer, hands-free voice conversation, live translate.
- Memory, saved prompts, search and pin chats, export, business invoices, backup and restore.
- Installs like an app (PWA) and opens offline.

## Put it online (free) with GitHub Pages: Termux
```
unzip -o ~/storage/downloads/melalf-web.zip -d ~/melalf-web
cd ~/melalf-web
git init -b main
git add -A
git commit -m "Melalf web"
gh repo create melalf-web --public --source=. --remote=origin --push
gh api -X POST repos/YOUR-GITHUB-NAME/melalf-web/pages -f "source[branch]=main" -f "source[path]=/"
```
Your app will be at `https://YOUR-GITHUB-NAME.github.io/melalf-web/` in a minute or two.

## Install it
- Chrome / Edge (Windows, Mac, Linux, Android): open the link, click the install icon in the address bar (or the ⬇ Install button in the sidebar).
- iPhone / iPad: open the link in Safari, Share, Add to Home Screen.

## Good to know
- A few AI providers do not allow calls straight from a web page. If one fails with a network error, use a different key here, or use the Android app.
- Web search needs a free Tavily key (Settings, Connections). Voice recognition works best in Chrome and Edge.
- Keys are saved in this browser only. Do not use the web app on a shared computer.

## Desktop installers
The `desktop` folder of the main project wraps this same app as real `.exe`, `.dmg` and `.AppImage` files (built for free on GitHub, see `desktop/README.md`).
