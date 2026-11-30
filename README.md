# Hi, I'm Brian 👋

Full-stack developer from Tangerang, Indonesia, increasingly focused on **Web3**. I build dApps and DeFi products end to end: React front ends, typed Node.js APIs, and non-custodial wallet flows where the server only prepares unsigned transactions and the user's wallet does the signing.

I graduated in Information Technology from Universitas Multimedia Nusantara (2026) and I'm now doing a Master's in Data & AI Business Informatics at Swiss German University. I care about interfaces that feel right and about the systems underneath them not falling over.

🌐 [Portfolio](https://brian-ricky-budiman-portfolio.vercel.app/) · 💼 [LinkedIn](https://www.linkedin.com/in/brianrickybudiman/) · ✉️ brianrickyb@gmail.com

## Featured: Binwise, a DeFi copilot for liquidity providers

[**Binwise**](https://github.com/brianrickyb/dlmm-analytic-dashboard) · [live demo](https://binwise-six.vercel.app) helps liquidity providers on Meteora DLMM (Solana) decide where their range should be and whether it's still earning.

- **Plan from real data:** a Range Planner turns 90 days of daily closes into volatility-based range presets, with a historical stay-in-range backtest and impermanent loss at the edges.
- **Know what needs attention:** an action inbox ranks wallet positions by a 0-100 Range Health score, using position data read straight from the chain.
- **Act from your own wallet:** claim fees, withdraw, and rebalance in one flow on devnet. The API checks the cluster, program, pool and owner before it builds anything, and it never sees a key.
- **Fail safely:** multi-transaction flows stop on rejection, keep Solscan links even when an RPC response is lost, and never repeat a partial withdrawal.

`Solana` `@solana/web3.js` `Wallet Adapter` `Meteora DLMM SDK` `React 19` `TypeScript` `Fastify` `Supabase` `Vercel`

## Other projects

| Project | What it is | Stack |
| --- | --- | --- |
| **Sembako Terminal** *(repo private for now)* | Staple-food price monitoring for procurement analysts: 22 commodities, 6 cities, official PIHPS data, plus AI reports with two-layer guardrails and human approval in Telegram, now being wired up in n8n | Next.js, TypeScript, PostgreSQL, n8n, Gemini / Claude API |
| [**Unilever Indonesia Carbon Dashboard**](https://github.com/brianrickyb/unilever-indonesia-carbon-dashboard) | Independent Scope 1/2/3 emissions analysis from public sustainability reports that treats unreported values as unknown, never zero ([live](https://unilever-indonesia-carbon-dashboard.vercel.app/)) | JavaScript, Node.js, Vercel |
| [**GoFit**](https://github.com/brianrickyb/gofit-gamification) | My thesis: a gym membership app gamified with XP, badges, and challenges, grounded in MDA and Self-Determination Theory ([live](https://gofit-gamification.vercel.app/)) | React 18, TypeScript, Firebase |
| [**Gambling comment detection**](https://github.com/brianrickyb/online-gambling-ml-analysis) | NLP classifier for gambling spam in Indonesian YouTube comments (TF-IDF + Logistic Regression, 99.1% accuracy, 90.4% recall on unseen gambling sites) | Python, scikit-learn, FastAPI, Docker |

## Tech I work with

- **Blockchain & Web3:** wallet integration, unsigned transactions & client-side signing, on-chain program / protocol SDK integration, DeFi / concentrated liquidity; Solana, @solana/web3.js, Meteora DLMM SDK
- **Front-end:** React, Next.js, TypeScript, Tailwind CSS, Radix UI / shadcn, Framer Motion
- **Back-end & data:** Node.js, Fastify, Express, FastAPI, PostgreSQL, Supabase, Firebase
- **AI & automation:** Claude API, Gemini API, n8n, LLM output guardrails, prompt evaluation
- **.NET:** C#, Blazor, EF Core, ASP.NET Core Identity
- **Data & ML:** Python, scikit-learn, pandas, Power BI, Tableau
- **Testing & DevOps:** Vitest, React Testing Library, xUnit, pytest, Docker, GitHub Actions, Vercel

## Currently

- Taking Binwise further: alerts and hedging are next on its roadmap
- Open to full-stack roles, especially in Web3 / DeFi
