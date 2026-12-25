# FinRadar

Ask about public companies in plain English: their financials, the funds that own them, and what insiders are buying and selling. FinRadar answers mainly from SEC filings, with market prices and other official data where a question needs them.

## Questions to try

- Show Apple's latest annual income statement as filed.
- Get me Berkshire Hathaway's five largest reported positions.
- Show net insider trading activity by sector over the last 30 days.
- Show aggregate fund activity in AAPL over recent reported quarters.

## What you can look up

- **Company financials:** income statements, balance sheets and cash flow statements as each company filed them, figures and ratios over time, and results by segment and region.
- **Stock screens:** companies that meet the financial limits you set, such as margins or growth.
- **Fund holdings:** what hedge funds and other large investors report each quarter (Form 13F), what mutual funds and ETFs hold (Form N-PORT), and who owns a stock.
- **Insider trades:** buying and selling by executives, directors and large owners (Forms 3, 4 and 5).
- **Activists and large owners:** investors who report owning more than 5% of a company (Schedules 13D and 13G).
- **SEC filings:** a company's filings and the documents in them.

Holdings are as of each report's date, not live positions. FinRadar gives you data for research. It doesn't place trades or give investment advice.

## Get started

1. Add the plugin and connect FinRadar. In Claude, that is under **Connectors** on the plugin's page.
2. Sign in to FinRadar and select **Allow**. New to FinRadar? Enter an email and a password in the same window and select **Create a free account**. Open the link we email you, then connect again.
3. Ask one of the questions above.

You need a FinRadar API account (api.finradar.ai). It is separate from a membership on the finradar.ai website.

Most lookups use tokens, the credits in that account. A free account comes with tokens to start and needs no credit card. See [plans and prices](https://api.finradar.ai/pricing).

## If something doesn't work

- **Your assistant doesn't use FinRadar.** Check that FinRadar is connected and switched on for the chat, and name FinRadar in your question.
- **Sign-in didn't finish.** Connect again and complete the FinRadar window. A new account works only after you open the link in our email.
- **A lookup fails with a balance message.** Your tokens are used up. Add credit on your [wallet page](https://api.finradar.ai/account/wallet).

Still stuck? Write to support@finradar.ai, or read the [setup guide](https://api.finradar.ai/integrations/mcp).

## What the plugin sends

The plugin is a set of instructions for your AI assistant and a connection to FinRadar. It runs no program on your computer and stores nothing itself.

To look something up, your assistant sends FinRadar's service on finradar.ai the details of the request, such as a ticker, a fund's name, dates, or the holdings you ask it to analyze. FinRadar doesn't receive the rest of your conversation. When your assistant needs a detail about a lookup, it may also read FinRadar's public documentation.

FinRadar records each request under your account, for billing and support and to run and improve the service. Our [privacy policy](https://mcp.finradar.ai/privacy-policy/) says more.

You sign in on FinRadar's own page, so neither your assistant nor this plugin sees your password.

## Use it in a terminal

In Claude Code:

~~~sh
claude plugin marketplace add finradar-ai/plugins
claude plugin install finradar@finradar
~~~

Start Claude Code, type `/mcp`, choose finradar and sign in. For automatic updates, type `/plugin`, open **Marketplaces**, choose finradar and select **Enable auto-update**.

In Codex:

~~~sh
codex plugin marketplace add finradar-ai/plugins --ref main
codex plugin add finradar@finradar
~~~

Sign in to FinRadar when asked. To update, run `codex plugin marketplace upgrade finradar`.

## License

Copyright 2026 FinRadar.ai, Inc.

The files in this package, except the FinRadar logo, are licensed under the [Apache License 2.0](LICENSE). That license doesn't cover FinRadar's name, logo, data or service, which follow our [terms](https://finradar.ai/terms-conditions/).
