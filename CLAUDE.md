# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file Streamlit web app (`streamlit_app.py`) that renders a password-gated, read-only dashboard for a personal stock/options portfolio held across two brokers (Moomoo and Standard Chartered Bank). Live equity prices come from Yahoo Finance via `yfinance`; options are valued from static figures with no live feed.

## Commands

```bash
pip install -r requirements.txt        # install deps
streamlit run streamlit_app.py         # run locally (serves on http://localhost:8501)
```

There are no tests, linter config, or build step in this repo.

The login password is read from `st.secrets["password"]`. For local runs, create `.streamlit/secrets.toml` containing `password = "..."` (this directory is untracked and should never be committed). On Streamlit Community Cloud, set the same secret in the app settings.

## Architecture & conventions

The entire app is one top-to-bottom script in `streamlit_app.py`, organized into banner-commented sections. Execution order matters because Streamlit re-runs the whole script on every interaction:

1. `st.set_page_config(...)` must remain the first Streamlit call.
2. `check_password()` gates everything; `st.stop()` halts the run until authenticated. Auth state lives in `st.session_state.authenticated`.
3. Portfolio holdings are hardcoded as module-level constants — `MOOMOO_STOCKS`, `MOOMOO_OPTIONS`, `SCB_STOCKS` (lists of tuples), plus `CATEGORIES` and `COMBINED_EXPOSURES`. **Updating the portfolio means editing these constants directly** — there is no database or external data source for holdings.
4. `fetch_prices()` is the only network call, decorated with `@st.cache_data(ttl=300)` (5-minute cache). It takes a `tuple` (hashable, required for caching) and returns `{ticker: price | None}`. The "🔄 Refresh" button calls `st.cache_data.clear()`.
5. `build_*_df` / `*_totals` functions turn the constants + prices into DataFrames and aggregate numbers; `show_*` functions handle pandas Styler formatting and `st.dataframe` rendering. Keep computation and display separate as they currently are.

Key conventions to preserve:
- A missing price is represented as `None` and must flow through gracefully (rows show `N/A`, totals drop NaNs via `dropna`). Always guard division by cost basis with `... if cost else 0.0`.
- Tuple field order in the holdings constants is positional and load-bearing: stocks are `(ticker, shares, avg_cost)`; options are `(description, contracts, cost_per_share, value_per_share)` where each contract = 100 shares. P&L percentages are colored via `_color_signed` (green `#2ecc71` / red `#e74c3c`).
- Tickers use Yahoo Finance symbology (e.g. `BRK-B`, not `BRK.B`).
- The combined ticker list for pricing is derived by de-duplicating across both stock accounts; options are excluded from live pricing.

Several derived sections (Sector Weights, Concentration Flags at >15%, MSFT Cluster, Combined Exposures) recompute from `prices` + the constants. If you add or rename a holding, check these downstream sections — some (e.g. the MSFT cluster) reference share counts and tickers literally.
