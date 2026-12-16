# Affiliate Link Map

> **For Affiliate Bot:** replace each `#AFFILIATE:...` placeholder with the live tracking URL.
> Keep slugs stable — posts and the hub reference these IDs.

| Slug | Product | Placeholder | Live URL | Notes |
|------|---------|-------------|----------|-------|
| `chatgpt-plus` | ChatGPT Plus | `#AFFILIATE:chatgpt-plus` | _pending_ | OpenAI ChatGPT Plus / Team |
| `claude-pro` | Claude Pro | `#AFFILIATE:claude-pro` | _pending_ | Anthropic Claude Pro / Team |
| `notion-ai` | Notion AI | `#AFFILIATE:notion-ai` | _pending_ | Notion + Notion AI add-on |
| `make` | Make.com | `#AFFILIATE:make` | _pending_ | Make (Integromat) cloud |
| `n8n-cloud` | n8n Cloud | `#AFFILIATE:n8n-cloud` | _pending_ | n8n Cloud hosted |
| `descript` | Descript | `#AFFILIATE:descript` | _pending_ | Descript Creator/Pro |
| `capcut` | CapCut | `#AFFILIATE:capcut` | _pending_ | CapCut Pro |
| `midjourney` | Midjourney | `#AFFILIATE:midjourney` | _pending_ | Midjourney subscription |
| `cursor` | Grok Build (formerly Cursor) | `#AFFILIATE:cursor` | _pending_ | Renamed Grok Build on Nov 30, 2026; new buyers via The X Subscription (Plus/Premium/Super/Ultra), legacy Cursor Pro/Pro+/Ultra continue. Slug kept stable |
| `github-copilot` | GitHub Copilot | `#AFFILIATE:github-copilot` | _pending_ | Copilot Individual/Business |
| `convertkit` | ConvertKit (Kit) | `#AFFILIATE:convertkit` | _pending_ | Kit / ConvertKit creator plan |
| `beehiiv` | Beehiiv | `#AFFILIATE:beehiiv` | _pending_ | Beehiiv Scale / Max |
| `gumroad` | Gumroad | `#AFFILIATE:gumroad` | _pending_ | Gumroad creator store |
| `meta-muse` | Meta Muse | `#AFFILIATE:meta-muse` | _pending_ | muse.ai — partner link TBD |
| `sesame` | Sesame | `#AFFILIATE:sesame` | _pending_ | Sesame iOS agents — partner link TBD |
| `gemini-spark` | Gemini Spark | `#AFFILIATE:gemini-spark` | _pending_ | Google AI Pro / Spark |
| `kimi` | Kimi (Moonshot AI) | `#AFFILIATE:kimi` | _pending_ | Kimi Plus/Pro/Max/Ultra membership (incl. Kimi Code) — partner link TBD |
| `perplexity` | Perplexity Pro / Max | `#AFFILIATE:perplexity` | _pending_ | Perplexity Max (Teammates, Computer credits) — partner link TBD |
| `openrouter` | OpenRouter | `#AFFILIATE:openrouter` | _pending_ | OpenRouter API credits (GPT-6 Luna Decisions, Gemini Decision 1 rolling out) — partner link TBD |
| `qwen` | Qwen (Alibaba QwenCloud) | `#AFFILIATE:qwen` | _pending_ | QwenCloud API / Token Plan (Qwen4-Max) — partner link TBD |
| `elevenlabs` | ElevenLabs | `#AFFILIATE:elevenlabs` | _pending_ | ElevenLabs Agents / voice plans — ElevenLabs runs an affiliate program; partner link TBD |
| `coderabbit` | CodeRabbit | `#AFFILIATE:coderabbit` | _pending_ | CodeRabbit Essentials / Team (AI PR review) — affiliate program on Dub (partners.dub.co/coderabbit, $30 per lead); partner link TBD |
| `devin` | Devin (Cognition) | `#AFFILIATE:devin` | _pending_ | Devin Pro / Max / Teams (Devin Desktop, ex-Windsurf; SWE-2.1) — partner link TBD |
| `otter` | Otter.ai | `#AFFILIATE:otter` | _pending_ | Otter Pro / Business (AI meeting notes; Black Friday 50% off annual with code) — partner link TBD |
| `fireflies` | Fireflies.ai | `#AFFILIATE:fireflies` | _pending_ | Fireflies Pro / Business (AI meeting notes) — partner link TBD |
| `fathom` | Fathom | `#AFFILIATE:fathom` | _pending_ | Fathom Team / Business (AI meeting notes) — partner link TBD |
| `amazon-bedrock` | Amazon Bedrock | `#AFFILIATE:amazon-bedrock` | _pending_ | AWS pay-per-token model API (Amazon Ergo $1/$3, Claude, OpenAI Daybreak models) — partner link TBD |
| `kiro` | Kiro (AWS) | `#AFFILIATE:kiro` | _pending_ | Kiro Pro $20 / Pro+ $40 / Pro Max $100 / Power $200 credit plans (Amazon Ergo preview at 1.2x credits) — partner link TBD |
| `minimax` | MiniMax (M Plan / API) | `#AFFILIATE:minimax` | _pending_ | MiniMax M Plan Go/Explore/Build/Scale ($22/$55/$132/$200; also unlocks MiniMax Code) and pay-as-you-go API (MiniMax M4 $0.80/$3.10) — partner link TBD |
| `1password` | 1Password | `#AFFILIATE:1password` | _pending_ | Password manager (individual / families / business); recommended baseline for individuals in post-quantum coverage — partner link TBD |
| `suno` | Suno | `#AFFILIATE:suno` | _pending_ | Suno Pro / Premier / Platinum (AI music, v6.1) — partner link TBD |

## Placeholder convention

In HTML and markdown content, use:

```html
<a class="btn primary" href="#AFFILIATE:cursor">Try Cursor</a>
```

Affiliate Bot should rewrite `href="#AFFILIATE:<slug>"` → live URL and optionally add `rel="sponsored noopener"`.

## Official fallbacks (until live)

| Slug | Official |
|------|----------|
| chatgpt-plus | https://chatgpt.com/ |
| claude-pro | https://claude.ai/ |
| notion-ai | https://www.notion.so/product/ai |
| make | https://www.make.com/ |
| n8n-cloud | https://n8n.io/cloud/ |
| descript | https://www.descript.com/ |
| capcut | https://www.capcut.com/ |
| midjourney | https://www.midjourney.com/ |
| cursor | https://grok.com/product/build (cursor.com still resolves) |
| github-copilot | https://github.com/features/copilot |
| convertkit | https://kit.com/ |
| beehiiv | https://www.beehiiv.com/ |
| gumroad | https://gumroad.com/ |
| meta-muse | https://muse.ai/ |
| sesame | https://www.sesame.com/ |
| gemini-spark | https://gemini.google.com/ |
| kimi | https://www.kimi.ai/ |
| openrouter | https://openrouter.ai/ |
| qwen | https://www.qwencloud.com/ |
| elevenlabs | https://elevenlabs.io/ |
| coderabbit | https://www.coderabbit.ai/ |
| devin | https://devin.ai/ |
| otter | https://otter.ai/ |
| fireflies | https://fireflies.ai/ |
| fathom | https://www.fathom.ai/ |
| amazon-bedrock | https://aws.amazon.com/bedrock/ |
| kiro | https://kiro.dev/pricing/ |
| minimax | https://www.minimax.io/m-plan |
| 1password | https://1password.com/ |
| suno | https://suno.com/ |
