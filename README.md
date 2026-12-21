# Gemma 4 on Cerebras: Bond Research Demo

Our project for the **Cerebras x Google Gemma 4 Hackathon**. We built it to test how Cerebras inference performs on our bond data at **AIQ Markets**, where we build AI-powered market intelligence tools for corporate bond trading desks.

Bond research means reading a lot of long, nearly identical filings and getting every number right. This project tests whether a fast open model can do that work: Gemma 4 31B on Cerebras reads bond filings, compares similar bonds, and answers questions, and [Lean 4](https://lean-lang.org/) checks the numbers.

## What's in the demo

There are two apps. Both run locally, and you can open both without API keys.

| App | What it does |
|---|---|
| **Speed comparison** (Next.js, port 3000) | Pick two bonds and watch Cerebras and a GPU provider write the same analysis side by side, with live time to first token and tokens per second. Lean then checks the yield, spread, coupon, maturity, and duration comparisons. |
| **Bond graph explorer** (Python, port 8765) | Browse 2,503 bond filings as a graph. Search in plain English, send parallel agents to research a group of bonds, or race Cerebras against a GPU on real filings. |

## Results

We ran one week of SEC bond filings (June 23–29, 2026) through Gemma 4 31B on Cerebras:

| Metric | Result |
|---|---|
| Filings found | 2,597 |
| Bonds extracted | 2,498 |
| Bond-to-bond comparisons kept | 5,128 |
| Model calls | 7,832, with 0 errors |
| Tokens processed | 11.6 million |
| Response time per call | 0.36 s median, 0.57 s p95 |
| Output speed (measured by Cerebras) | about 2,000 tokens/s median |
| Total run time | 2 h 18 min, with our client capped at 85 requests and 90k tokens per minute |

The raw numbers are in [`graph/METRICS_week1.json`](graph/METRICS_week1.json). This run only used Cerebras, so it is not a GPU benchmark.

## Run it

### 1. Get the code

```bash
git clone https://github.com/zekey-huang/gemma-demo.git
cd gemma-demo
```

You need [Node.js](https://nodejs.org/) 20.9+ and [pnpm](https://pnpm.io/installation) for the speed comparison, and Python 3.10+ for the graph explorer. The graph explorer has no Python packages to install.

### 2. Add API keys (optional)

Create a file named `.env.local` in the project root:

```bash
CEREBRAS_API_KEY=your_cerebras_key
CEREBRAS_MODEL=gemma-4-31b

# The GPU side of the comparison. Any OpenAI-compatible API works.
GPU_API_KEY=your_together_key
GPU_BASE_URL=https://api.together.xyz/v1
GPU_MODEL=google/gemma-4-31B-it
GPU_LABEL=Together AI
```

Set `GPU_MODEL` for a fair test. If you leave it out, the speed comparison uses Gemma 3 27B on the GPU side.

The Python search, agents, and pipeline read the Cerebras key from a second file:

```bash
grep '^CEREBRAS_' .env.local > .cerebras.env
```

Git ignores both files. Don't commit your keys.

**Without keys:** the speed comparison replays a canned answer at preset speeds and labels it "simulated". Those are not real measurements. In the graph explorer you can still browse the graph, but search, agents, and the race need keys.

### 3. Start the speed comparison

```bash
pnpm install
pnpm dev
```

Open http://localhost:3000, pick two bonds, and run the comparison.

To turn on the Lean checks, install Lean 4 with [elan](https://github.com/leanprover/elan). The app looks for it at `~/.elan/bin/lean`; set `LEAN_BIN` in `.env.local` if yours is somewhere else. Without Lean, the app still runs but the claims show as unverified.

### 4. Start the graph explorer

In a second terminal:

```bash
python3 ui/server.py
```

Open http://localhost:8765. Try searching for "Schwab bonds", or type `/parallel agents` to research the bonds you have in focus. The top effort level, `nuclear`, also sends Gemma a screenshot of the filing, which currently needs Google Chrome on macOS.

## How it works

```
SEC EDGAR filings
      │  bondsec.py         find and download bond filings
      ▼
Gemma 4 on Cerebras
      │  agents/run.py      extract terms, compare similar bonds, drop unsupported differences
      ▼
Lean 4
      │  agents/lean_gen.py  check the extracted facts and comparisons
      ▼
Bond graph
         ui/                explore, search, and research
```

Lean checks that the arithmetic and comparisons follow from the extracted numbers. It does not check that Gemma read those numbers correctly from the filing, and it does not check the written analysis.

## About the data

- **Graph explorer:** real, public filings from SEC EDGAR. About 91% are bank structured notes rather than plain corporate bonds ([full breakdown](docs/FILING_ANALYSIS.md)).
- **Speed comparison:** 17 sample bonds in [`data/bonds.json`](data/bonds.json). The issuers are real, but the prices, yields, and ratings are **made up for the demo**. The "Gemma reads the filing" step at the top of the page is also pre-recorded.

Nothing here is investment advice.

## Rebuild the data (optional)

The data is already in the repo, so you only need this to process new filings. The SEC requires a contact on every request, so first change `UA` at the top of `bondsec.py` to your own name and email.

```bash
# Process a small batch of recent filings (needs a Cerebras key)
python3 agents/run.py --days 7 --max-docs 20 --prefix test

# Check the results with Lean (needs `lean` on your PATH)
python3 agents/lean_gen.py --prefix test
```

Results go to `graph/nodes_test.jsonl` and `graph/edges_test.jsonl`. To see them in the explorer, set `PREFIX = "test"` in `ui/build_data.py`, run `python3 ui/build_data.py`, and restart the server. This replaces the explorer's current data in `ui/data/`.

## Project layout

| Path | Contents |
|---|---|
| `app/`, `components/`, `lib/` | Speed comparison app |
| `ui/` | Graph explorer and its server |
| `agents/` | Gemma pipeline, Cerebras client, and Lean generation |
| `bondsec.py`, `enrich.py`, `tenk.py` | Scrapers for bond filings, CUSIP details, and 10-K/10-Q reports |
| `graph/` | Extracted bonds, comparisons, Lean output, and run metrics |
| `data/` | Sample bonds and the 10-K/10-Q list |
| `demo/`, `viz/` | Earlier standalone HTML demos |
| `kernels/` | Separate ARM kernel experiment, not used by the apps |

## More docs

- [Scraper reference](docs/SCRAPER.md): how EDGAR works, record format, and known issues
- [Agent design](agents/README.md): how the Gemma agents are split up
- [Filing analysis](docs/FILING_ANALYSIS.md): what the week of filings contains
- [Gemma multimodal](docs/MULTIMODAL.md): how to make the filing-reading step live
- [10-K/10-Q design](docs/AIQ_10K_INTEGRATION.md): a plan for adding issuer financials
