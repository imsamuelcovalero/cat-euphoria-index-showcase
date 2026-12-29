![Cat Euphoria Index · daily market sentiment for US equities and Bitcoin](assets/banner.gif)

[Open dashboard ↗](https://cat-euphoria-index.vercel.app/) · [Case study ↗](https://imsamuelcovalero.vercel.app/en/projects/cat-euphoria-index) · [Architecture](#architecture) · [Português](README.pt-BR.md)

A sentiment score tells you little if you can’t tell which observations are missing. I built Cat Euphoria Index to show each daily reading alongside its coverage and the age of its inputs.

> This showcase documents the system. The application source is private.

## Architecture

How does a reading reach the dashboard?

![Daily job in Go, PostgreSQL storage and static publication on Vercel](assets/pipeline.gif)

1. **Collect.** A daily job in Go records observations for each market.
2. **Persist.** PostgreSQL stores the observations behind each daily reading.
3. **Publish.** The React and TypeScript dashboard on Vercel reads a static snapshot prepared for public use.

The browser doesn’t rebuild the index from live requests. Readers can inspect the same recorded snapshot, but a recent publication can still contain older data. That’s why the interface shows freshness for individual components.

## What to check in the public beta

Select a date and compare the index with its components. Which observations were available that day? Which were already stale or outside the selected window?

![Cat Euphoria Index dashboard with US and BTC readings](assets/dashboard.webp)

*Example from the public dashboard, not a live reading.*

## Why the signals stay separate

The US market and Bitcoin follow different trading schedules. I distinguish the status of each reading so a preliminary result doesn’t look like an official index.

| Reading | Role |
| --- | --- |
| Fear & Greed US | Official daily sentiment index for US equities. |
| Compra/Venda US | Complementary diagnostic of market asymmetry. |
| Fear & Greed BTC | Preliminary daily reading for a 24/7 market. |
| Compra/Venda BTC | Candidate signal evaluated separately from the main index. |

The experimental Crises Index stays outside the main score. Bitcoin Market Lab displays recorded observations without adding a new score or collection process.

**Limits.** The readings provide research context. They do not predict market turns or recommend trades.

---

Samuel Covalero · [Portfolio](https://imsamuelcovalero.vercel.app/) · [Static banner](assets/banner.png) · [Static diagram](assets/pipeline.png)
