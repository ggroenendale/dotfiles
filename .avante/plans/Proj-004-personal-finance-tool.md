# Project Plan: Personal Finance CLI Tool

> **⚠️ AGENT SAFETY LOCK — READ BEFORE PROCEEDING**
>
> **DO NOT EXECUTE ANY WORK ON THIS PROJECT WITHOUT EXPLICIT USER AUTHORIZATION.**
>
> This project plan is a reference document only. No work may be performed on any phase, step, or deliverable unless the user has given a clear, unambiguous instruction to do so in the current conversation.
>
> **Rules for AI agents:**
>
> 1. **Do not** start, continue, or resume any work on this project autonomously.
> 2. **Do not** create, modify, or delete any files related to this project unless the user explicitly asks you to.
> 3. **Do not** assume that because this file exists, work is authorized — it is not.
> 4. **Do not** offer to begin working on any phase or step. Wait for the user to ask.
> 5. If the user asks a general question about this plan (e.g., "what's in Phase 3?"), answer the question only — do not offer to execute it.
> 6. If the user gives a specific instruction to modify or execute part of this plan, proceed only with that exact instruction.
>
> **Why this exists:** AI agents lose context between sessions. Without this lock, an agent could resume a previous conversation's context and start modifying files or running commands without the user's knowledge or consent. This lock ensures the user remains in control at all times.
>
> **To authorize work:** The user will explicitly say something like "Start Phase 0" or "Work on step 1.1". Until then, do nothing.

## Table of Contents

- [Project Overview](#project-overview)
  - [Goals and Objectives](#goals-and-objectives)
  - [Success Criteria](#success-criteria)
- [Project Scope](#project-scope)
  - [In Scope](#in-scope)
  - [Out of Scope](#out-of-scope)
  - [Deliverables](#deliverables)
- [Dependencies](#dependencies)
  - [Internal Dependencies](#internal-dependencies)
  - [External Dependencies](#external-dependencies)
- [Work Breakdown](#work-breakdown)
  - [Phase 0 — Foundation & Data Model](#phase-0--foundation--data-model)
  - [Phase 1 — Manual Transaction Entry & Core CLI](#phase-1--manual-transaction-entry--core-cli)
  - [Phase 2 — SoFi Account Integration](#phase-2--sofi-account-integration)
  - [Phase 3 — Student Loan Tracking](#phase-3--student-loan-tracking)
  - [Phase 4 — 401k & Investment Tracking](#phase-4--401k--investment-tracking)
  - [Phase 5 — Budgeting & Reporting](#phase-5--budgeting--reporting)
  - [Phase 6 — Net Worth Dashboard & Visualization](#phase-6--net-worth-dashboard--visualization)
  - [Phase 7 — Neovim Integration](#phase-7--neovim-integration)
  - [Phase 8 — Encryption & Security](#phase-8--encryption--security)
  - [Phase 9 — Automation & Scheduled Tasks](#phase-9--automation--scheduled-tasks)
- [Resources](#resources)
  - [Infrastructure Requirements](#infrastructure-requirements)
  - [Development Environment](#development-environment)
  - [Budget and Costs](#budget-and-costs)
  - [External Services](#external-services)
- [Validation and Testing](#validation-and-testing)
  - [Validation Requirements](#validation-requirements)
  - [Testing Requirements](#testing-requirements)
- [Risks and Issues](#risks-and-issues)
  - [Key Risks](#key-risks)
  - [Current Issues](#current-issues)
- [Notes](#notes)
- [Revision History](#revison-history)

## Project Overview

**Project ID:** Proj-004
**Status:** Planning
**Start Date:** TBD
**Target Completion:** TBD
**Last Updated:** 2026-05-22

### Goals and Objectives

- **Primary Goal:** Build a personal finance CLI tool that tracks all financial accounts (SoFi checking/savings, student loans, 401k) in one place, with budgeting, reporting, and net worth tracking.
- **Key Objectives:**
  1. Create a local-first, plain-text finance system that lives in the dotfiles repo
  2. Track SoFi account balances and transactions (manual CSV import or API)
  3. Track student loan balances, interest rates, and payoff progress
  4. Track 401k balance and investment performance
  5. Provide budgeting categories, monthly reports, and net worth snapshots
  6. Integrate with Neovim for quick entry and review

### Success Criteria

- Can see all account balances in one CLI command
- Can add a transaction in under 10 seconds
- Monthly budget vs actual report is generated
- Net worth trend is tracked over time
- Student loan payoff scenarios can be modeled
- All financial data is encrypted at rest (optional, opt-in)

## Project Scope

### In Scope

- CLI tool written in Python (uses `rich` for terminal UI, `click` for CLI framework — both already installed)
- SQLite database for local storage (no external dependencies)
- Manual transaction entry with categories
- SoFi account balance tracking (SimpleFIN API or manual CSV import)
- Student loan tracking (balance, interest rate, minimum payment, extra payments)
- 401k tracking (balance, contributions, employer match, investment allocation)
- Monthly budgeting with category limits
- Net worth calculation and history
- Reporting (monthly spend, category breakdown, net worth over time)
- Neovim integration (status line widget, keybindings for quick entry)
- Optional encryption of sensitive data

### Out of Scope

- Bill pay or transaction initiation
- Tax preparation or tax forms
- Investment trading or portfolio rebalancing
- Multi-user support
- Web UI or mobile app
- Credit score tracking
- Receipt scanning or OCR

### Deliverables

| # | Phase Name | Description | Completed By |
| --- | ---------- | ----------- | ------------ |
| 1 | Phase 0 | Foundation & Data Model | Phase 0 |
| 2 | Phase 1 | Manual Transaction Entry & Core CLI | Phase 1 |
| 3 | Phase 2 | SoFi Account Integration | Phase 2 |
| 4 | Phase 3 | Student Loan Tracking | Phase 3 |
| 5 | Phase 4 | 401k & Investment Tracking | Phase 4 |
| 6 | Phase 5 | Budgeting & Reporting | Phase 5 |
| 7 | Phase 6 | Net Worth Dashboard & Visualization | Phase 6 |
| 8 | Phase 7 | Neovim Integration | Phase 7 |
| 9 | Phase 8 | Encryption & Security | Phase 8 |
| 10 | Phase 9 | Automation & Scheduled Tasks | Phase 9 |

## Dependencies

### Internal Dependencies

- **dotfiles repo structure**: Tool lives in `.local/bin/finance/` following the pattern of `screenshot-scripts/` and `ssh-scripts/`
- **bash aliases**: Quick commands added to `.config/bash/50-functions.sh`
- **Neovim config**: Lualine component and keybindings in `.config/nvim/lua/geoff/plugins/`

### External Dependencies

- **Python 3.14+**: Already installed
- **`rich`**: Already installed (terminal UI framework)
- **`click`**: Already installed (CLI framework)
- **Python `sqlite3`**: Built-in, no install needed
- **SimpleFIN Bridge** (primary): $15/year automated bank data via single REST endpoint
  - Python package `simplefin` available (optional, can use stdlib directly)
  - Claims to support 25+ institutions — SoFi & Fidelity support is unverified, needs empirical testing
  - Read-only access — no transaction initiation possible
- **SoFi CSV export** (fallback): Manual download from SoFi website (free)
  - **Banking (Checking/Savings)**: CSV export confirmed working via web interface
- **Fidelity CSV export** (fallback): Manual download from Fidelity website (free)
  - **401k**: CSV export available for transactions and holdings
- **Playwright** (experimental): Browser automation for scraping financial data directly
  - `pip install playwright` + `playwright install chromium`
  - User authenticates manually in a browser window — no credentials stored
  - Session cookies can be cached for reuse

### Alternative Data Sources (if SimpleFIN doesn't work)

If SimpleFIN doesn't support SoFi or Fidelity, these alternatives were researched as potential replacements or supplements:

| Solution | Pricing | Notes |
|----------|---------|-------|
| **Buxfer API** | $23.99/month (Prime tier) | Full budgeting platform with API. Handles bank sync via Plaid (20,000+ institutions). API gives accounts, transactions, budgets, tags. **But**: API is locked behind the most expensive Prime tier ($288/yr), and you're paying for a whole budgeting app just to use its data pipe. |
| **Plaid API** | Free tier unclear for solo devs; typically $0.50–$2.00 per connection/month | Industry standard. May have a free tier for small-scale use. Requires application approval. Adds complexity vs SimpleFIN's single-endpoint simplicity. |
| **YNAB API** | Free (with YNAB subscription $14.99/month) | Read-only API access to YNAB budget data. Requires YNAB subscription. YNAB handles bank sync on its end. Same problem as Buxfer — paying for a full app just for the API. |

**Comparison: SimpleFIN vs Buxfer**

| Aspect | SimpleFIN ($15/yr) | Buxfer Prime ($288/yr) |
|--------|-------------------|----------------------|
| **What you get** | Raw JSON data pipe | Full budgeting platform + API |
| **Bank sync** | You build it (SimpleFIN provides the endpoint) | Handled for you (Plaid backend, 20k+ institutions) |
| **API access** | Core feature | Locked behind most expensive tier |
| **Categorization** | You build it | Built-in |
| **Budgeting** | You build it | Built-in |
| **Cost delta** | — | **19x more expensive** |

**Recommendation**: SimpleFIN is the clear winner for this project. At $15/year it's a pure data pipe — exactly what we need. Buxfer at $288/year is 19x the cost for a bunch of features we're building ourselves anyway. If SimpleFIN doesn't work for SoFi or Fidelity, CSV exports are the practical fallback — free and both institutions support them.

## Work Breakdown

### Phase 0 — Foundation & Data Model

**Goal:** Set up the project structure, database schema, and core data models.

#### Phase 0 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **Project Structure** | Directory layout, `__init__.py`, entry point |
| 2 | **Database Schema** | SQLite schema for accounts, transactions, budgets, net worth |
| 3 | **Data Models** | Python dataclasses/Pydantic models for all entities |
| 4 | **Database Migrations** | Simple migration system for schema changes |

#### 0.1 — Create project directory structure

- Create `.local/bin/finance/` directory
- Set up package structure: `finance/`, `finance/models/`, `finance/commands/`, `finance/utils/`
- Create main entry point: `finance/cli.py` with `click` group
- Create `__init__.py` files
- Add executable symlink or script wrapper

#### 0.2 — Design and implement database schema

Design SQLite schema covering:

- **accounts**: id, name, type (checking, savings, credit, loan, investment), institution, balance, currency, is_active, created_at, updated_at
- **transactions**: id, account_id, date, description, amount, category, subcategory, payee, notes, is_reconciled, created_at
- **categories**: id, name, parent_id, budget_amount, budget_period (monthly/yearly), icon
- **budgets**: id, category_id, period_start, period_end, planned_amount, notes
- **loan_details**: id, account_id, principal, interest_rate, term_months, origination_date, minimum_payment, lender, notes
- **investments**: id, account_id, asset_type (401k/IRA/brokerage/etc.), institution, employer_match_pct, contribution_pct, vesting_schedule
- **net_worth_snapshots**: id, date, total_assets, total_liabilities, net_worth, notes
- **recurring_transactions**: id, account_id, description, amount, category, frequency (weekly/biweekly/monthly/yearly), next_date, end_date, is_active

#### 0.3 — Implement database manager

- Create `finance/database.py` with connection management
- Implement `init_db()` to create tables on first run
- Implement `get_db()` context manager for safe connections
- Create simple migration system with version tracking
- Add `finance db init` CLI command

#### 0.4 — Create data model classes

- Create `finance/models/account.py`, `transaction.py`, `category.py`, `budget.py`, `loan.py`, `investment.py`, `snapshot.py`
- Each model has: `from_row()`, `to_dict()`, validation
- Use dataclasses (stdlib, no extra deps) or Pydantic if installed

### Phase 1 — Manual Transaction Entry & Core CLI

**Goal:** Build the core CLI interface for adding, listing, and managing transactions.

#### Phase 1 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **Account Management** | Add, list, update, deactivate accounts |
| 2 | **Transaction Entry** | Add transactions with categories, quick-add mode |
| 3 | **Transaction Listing** | List/filter transactions by date, category, account |
| 4 | **Category Management** | CRUD for categories with hierarchy |

#### 1.1 — Account management commands

- `finance account add` — interactive prompt for account details
- `finance account list` — table view of all accounts with balances
- `finance account update <id>` — update account details
- `finance account deactivate <id>` — soft-delete an account

#### 1.2 — Transaction entry system

- `finance add` — quick-add: `finance add 42.50 "Groceries at Kroger" --category food`
- `finance add --interactive` — guided prompt for full transaction details
- Support for split transactions (e.g., $100 dinner, $60 food + $40 drinks)
- Auto-complete for categories and payees (learned from history)

#### 1.3 — Transaction listing and search

- `finance list` — show recent transactions (default: last 30 days)
- `finance list --month 2026-05` — filter by month
- `finance list --category food` — filter by category
- `finance list --account checking` — filter by account
- `finance list --search "kroger"` — text search
- `finance list --output csv` — export to CSV

#### 1.4 — Category management

- `finance category add` — add category with optional parent
- `finance category list` — tree view of categories
- `finance category budget <name> <amount>` — set monthly budget for category

### Phase 2 — Data Integration: SimpleFIN API + CSV Import + Browser Scraping

**Goal:** Import SoFi transaction data through multiple paths — SimpleFIN Bridge API (automated), CSV import (manual), and browser-based scraping (experimental).

**Data Sources (all confirmed working):**
- **SoFi Banking (Checking/Savings)**: CSV export via web interface (gear icon → Export Transactions)
- **Fidelity 401k**: CSV export available for transactions and holdings
- **SimpleFIN Bridge**: $15/year automated API (SoFi & Fidelity support unverified, needs testing)
- **Browser scraping**: Experimental Playwright-based approach (see below)

**SimpleFIN Bridge Setup:**
1. User creates account at `bridge.simplefin.org` ($15/year)
2. Connects bank accounts (SoFi, etc.) through the bridge
3. Creates an "app connection" and gets a setup token
4. Tool exchanges setup token for permanent access URL
5. Access URL stored in `~/.config/finance/config.toml` (or env var)

**Browser Scraping Approach (Experimental):**

The scraping approach uses Playwright to automate a browser session where the user authenticates manually:

1. `finance scrape sofi` opens a Chromium browser window
2. User navigates to SoFi and logs in manually (no credentials stored by the tool)
3. Script detects successful authentication (waits for known post-login element)
4. Navigates to transaction history pages
5. Extracts transaction data from the DOM or network responses
6. Imports into the local database

Key design decisions:
- **No credential storage**: User authenticates manually each session
- **Session cookie caching**: Optional — cached cookies can skip re-auth for subsequent runs within the same day
- **DOM-based extraction**: Parse transaction rows from the page HTML
- **Network intercept**: Optionally capture JSON responses from SoFi's internal API for cleaner data
- **Headless mode**: Can run headless after auth is established (for automated syncs)

**SimpleFIN API Integration:**
- Single endpoint: `GET /accounts` with query params for filtering
- Returns JSON with accounts, balances, transactions, and holdings
- No OAuth, no refresh tokens, no rate limiting concerns
- Python stdlib `urllib.request` sufficient (zero deps) or optional `simplefin` package

#### Phase 2 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **SimpleFIN Client** | API client wrapping the `/accounts` endpoint |
| 2 | **Token Management** | Setup token → access URL exchange flow |
| 3 | **Automated Syncing** | Fetch balances and transactions on demand |
| 4 | **CSV Import** | SoFi CSV parser as fallback data source |
| 5 | **Browser Scraper** | Playwright-based SoFi data scraper (experimental) |

#### 2.1 — SimpleFIN API client

- Create `finance/data/simplefin.py` with `SimpleFINClient` class
- Methods: `get_access_url(setup_token)`, `get_accounts()`, `get_transactions(account_id, start_date)`
- Config management for access URL storage
- Error handling for network failures, invalid tokens
- Can use stdlib `urllib.request` (zero deps) or optional `simplefin` PyPI package

#### 2.2 — Token management & setup

- `finance simplefin setup` — interactive setup flow:
  1. Prompt user for setup token (paste from bridge.simplefin.org)
  2. Exchange for access URL via POST to bridge server
  3. Store access URL in config file
- `finance simplefin status` — show connection status
- `finance simplefin reset` — clear stored access URL

#### 2.3 — Automated syncing

- `finance sync` — fetch latest transactions from all SimpleFIN-connected accounts
- `finance sync --account ACT-xxx` — sync specific account
- Auto-deduplicate against existing transactions (match by transaction ID)
- Update account balances automatically
- `finance sync --dry-run` — preview what would be imported
- `finance sync --days 30` — sync last 30 days (default)

#### 2.4 — CSV import (fallback)

- `finance import sofi <file.csv>` — import SoFi CSV export
- Parse and match transactions to existing categories
- Flag unmatched transactions for categorization
- Handle deduplication (don't import same transaction twice)
- Extensible parser framework for other institutions

#### 2.5 — Browser-based scraping (experimental)

- `finance scrape sofi` — open browser, user authenticates, scrape transactions
- `finance scrape sofi --headless` — run headless (requires cached session)
- `finance scrape sofi --days 30` — scrape last 30 days
- `finance scrape sofi --cookies` — cache session cookies for reuse
- Create `finance/data/scraper.py` with `SoFiScraper` class
- Methods: `open_browser()`, `wait_for_auth()`, `scrape_transactions()`, `scrape_balances()`, `close()`
- Handle: login detection, pagination, rate limiting, session expiry
- Store scraped data in same format as CSV import for unified processing

### Phase 3 — Student Loan Tracking

**Goal:** Track student loan balances, interest, and model payoff scenarios.

#### Phase 3 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **Loan Account Setup** | Add loan accounts with terms |
| 2 | **Balance & Interest Tracking** | Track principal, interest accrual |
| 3 | **Payment Tracking** | Log payments, track extra payments |
| 4 | **Payoff Calculator** | Model payoff scenarios |

#### 3.1 — Loan account setup

- `finance loan add` — add loan with principal, rate, term, minimum payment
- `finance loan list` — show all loans with balances and rates
- Support multiple loans (grouped by servicer)

#### 3.2 — Interest and balance tracking

- `finance loan interest <id>` — calculate accrued interest since last update
- `finance loan update <id>` — update current balance (from servicer statement)
- Track interest rate changes over time

#### 3.3 — Payment logging

- `finance loan pay <id> <amount>` — log a payment (auto-splits to principal/interest)
- `finance loan pay <id> <amount> --extra 200` — flag extra principal payments
- `finance loan history <id>` — show payment history with amortization table

#### 3.4 — Payoff calculator

- `finance loan payoff <id>` — show projected payoff date at current payment rate
- `finance loan payoff <id> --extra 200/mo` — show impact of extra payments
- `finance loan payoff <id> --target 2028-06` — calculate required monthly payment
- Show total interest saved with extra payments

### Phase 4 — 401k & Investment Tracking (Fidelity)

**Goal:** Track Fidelity 401k balance, contributions, employer match, and investment performance. Data can be imported via CSV export (confirmed working), SimpleFIN API (unverified for Fidelity 401k), or browser scraping (experimental).

#### Phase 4 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **401k Account Setup** | Add 401k with contribution details |
| 2 | **Balance Tracking** | Periodic balance snapshots |
| 3 | **Contribution Tracking** | Track employee/employer contributions |
| 4 | **Performance View** | Simple return/growth tracking |

#### 4.1 — 401k account setup

- `finance 401k add` — add 401k with institution, employer match info
- `finance 401k list` — show all investment accounts

#### 4.2 — Balance tracking

- `finance 401k update <id> <balance>` — update current balance
- `finance 401k history <id>` — show balance history
- Track by investment fund/asset allocation (optional)

#### 4.3 — Contribution tracking

- `finance 401k contribute <id> <amount>` — log employee contribution
- `finance 401k match <id> <amount>` — log employer match
- `finance 401k summary` — show YTD contributions, match, total

#### 4.4 — Performance view

- `finance 401k return <id>` — calculate simple return (current - total contributions) / total contributions
- `finance 401k allocation <id>` — show asset allocation if tracked
- Track contribution rate changes over time

### Phase 5 — Budgeting & Reporting

**Goal:** Create monthly budgets, track spending against budget, and generate reports.

#### Phase 5 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **Budget Setup** | Set monthly category budgets |
| 2 | **Monthly Report** | Budget vs actual spending report |
| 3 | **Spending Trends** | Category spending over time |
| 4 | **Export** | Export reports to CSV/markdown |

#### 5.1 — Budget setup

- `finance budget set <category> <amount>` — set monthly budget for a category
- `finance budget set <category> <amount> --period 2026-06` — set for specific month
- `finance budget list` — show all budgets for current month
- `finance budget list --month 2026-06` — show budgets for specific month
- Budgets auto-roll over month to month (can override per month)

#### 5.2 — Monthly budget report

- `finance report monthly` — show current month budget vs actual
- Rich table with: Category | Budgeted | Spent | Remaining | % Used
- Color coding: green (< 80%), yellow (80-100%), red (> 100%)
- `finance report monthly --month 2026-05` — past month report
- `finance report monthly --year 2026` — full year overview

#### 5.3 — Spending trends

- `finance report trends` — show spending by category over last 6 months
- `finance report trends --category food` — drill into specific category
- `finance report trends --months 12` — show full year
- Simple ASCII bar charts using `rich`

#### 5.4 — Export

- `finance report monthly --output csv` — export to CSV
- `finance report monthly --output markdown` — export to markdown (for Obsidian/Neovim)
- `finance report trends --output csv`

### Phase 6 — Net Worth Dashboard & Visualization

**Goal:** Track net worth over time with a comprehensive dashboard view.

#### Phase 6 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **Net Worth Calculation** | Auto-calculate net worth from all accounts |
| 2 | **Net Worth History** | Track net worth over time with snapshots |
| 3 | **Dashboard View** | Single command showing full financial picture |
| 4 | **Goals Tracking** | Set and track financial goals |

#### 6.1 — Net worth calculation

- `finance networth` — show current net worth with asset/liability breakdown
- Auto-calculates: total assets (checking + savings + 401k) - total liabilities (loans + credit cards)
- Rich table showing each account with type and balance
- `finance networth --details` — show all accounts contributing

#### 6.2 — Net worth history

- `finance networth snapshot` — record a net worth snapshot (auto or manual)
- `finance networth history` — show net worth over time (table or chart)
- `finance networth history --months 12` — show last 12 months
- Track progress toward positive net worth / milestones

#### 6.3 — Dashboard view

- `finance dashboard` — single command showing everything:
  - Account balances summary
  - Monthly budget status
  - Net worth (current + trend arrow)
  - Upcoming recurring transactions
  - Student loan payoff progress
- Designed as the default `finance` command (no subcommand)

#### 6.4 — Goals tracking

- `finance goal add` — add a financial goal (e.g., "Pay off loan X by 2028")
- `finance goal list` — show goals with progress bars
- `finance goal <id>` — show detailed goal progress
- Goal types: payoff target, savings target, net worth milestone

### Phase 7 — Neovim Integration

**Goal:** Integrate the finance tool into Neovim for quick access and visibility.

#### Phase 7 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **Lualine Component** | Show net worth or budget status in status line |
| 2 | **Quick Keybindings** | Neovim keybindings for finance commands |
| 3 | **Floating Terminal** | Run finance commands in a Neovim floating window |

#### 7.1 — Lualine component

- Add `finance` component to lualine config (following `deepseek-budget` pattern)
- Shows: net worth or "Budget: 65% used" in status line
- Color-coded: green/yellow/red based on budget health
- Click to open dashboard (if using mouse)

#### 7.2 — Quick keybindings

- `<leader>fd` — open finance dashboard in floating terminal
- `<leader>fa` — quick-add transaction (prompts in command line)
- `<leader>fb` — show budget status
- `<leader>fn` — show net worth

#### 7.3 — Floating terminal integration

- Use `vim.cmd.terminal` or `toggleterm.nvim` to run finance commands
- `:Finance dashboard` — custom Neovim command
- `:Finance add 42.50 "Groceries" --category food` — add from Neovim
- Parse output and show in quickfix list for transactions

### Phase 8 — Encryption & Security

**Goal:** Optionally encrypt sensitive financial data at rest.

#### Phase 8 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **Encryption Setup** | Initialize encrypted database |
| 2 | **Key Management** | Manage encryption keys |
| 3 | **Encrypted Config** | Store API keys and secrets |

#### 8.1 — Encryption setup

- `finance encrypt init` — initialize encrypted database with a passphrase
- Uses `cryptography` library (already installed) with Fernet symmetric encryption
- Encrypts the entire SQLite database file
- `finance encrypt unlock` — decrypt database for the session (stores key in memory)
- `finance encrypt lock` — re-encrypt and clear key from memory

#### 8.2 — Key management

- Passphrase-based key derivation (Argon2 or PBKDF2)
- Optional: store key in system keyring (via `keyring` library)
- `finance encrypt change-passphrase` — change passphrase
- `finance encrypt status` — show whether database is currently unlocked

#### 8.3 — Encrypted config

- Store API keys (Plaid, SimpleFIN) in encrypted config file
- `finance config set plaid_client_id <value>` — set encrypted config value
- `finance config get plaid_client_id` — retrieve (only when unlocked)
- Config file stored at `~/.config/finance/config.enc`

### Phase 9 — Automation & Scheduled Tasks

**Goal:** Automate recurring tasks like balance snapshots and payment reminders.

#### Phase 9 Deliverables

| # | Deliverable | Description |
| --- | ----------- | ----------- |
| 1 | **Recurring Transactions** | Auto-create recurring transactions |
| 2 | **Balance Reminders** | Remind to update balances periodically |
| 3 | **Systemd Timer** | Optional systemd timer for automation |

#### 9.1 — Recurring transactions

- `finance recurring list` — show all recurring transactions
- `finance recurring add` — add recurring transaction (paycheck, rent, subscriptions)
- `finance recurring apply` — create transactions for upcoming period
- Auto-apply on `finance dashboard` if any are due

#### 9.2 — Balance reminders

- `finance remind` — check if any accounts need balance updates
- Configurable intervals per account type (checking: weekly, 401k: monthly)
- Desktop notifications via `mako`/`notify-send` when reminders are due

#### 9.3 — Systemd timer (optional)

- Create `finance-snapshot.service` and `finance-snapshot.timer`
- Weekly net worth snapshot automation
- Monthly budget rollover
- `finance setup systemd` — install systemd timer files

## Resources

### Infrastructure Requirements

- **Local storage only**: SQLite database at `~/.local/share/finance/finance.db`
- **No cloud services required**: Everything runs locally
- **Optional API access**: SimpleFIN Bridge if automated sync is desired

### Development Environment

- **Hardware**: Current Arch Linux desktop (already set up)
- **Software/Tools**: Python 3.14+, Neovim, git
- **Development Stack**: Python with `click` + `rich` + `sqlite3`

### Budget and Costs

- **Infrastructure Costs**: $0 (everything runs locally)
- **Service Costs**: $15/year for SimpleFIN Bridge (optional, only if automated sync is desired)
- **Total Budget**: $0 (manual) or $15/year (with SimpleFIN)

### External Services

- **SimpleFIN Bridge** (primary): $15/year for automated bank data via REST API
- **SoFi**: Manual CSV export (free, fallback if SimpleFIN doesn't support SoFi)

## Validation and Testing

### Validation Requirements

- [ ] **Transaction accuracy**: Entered amounts match bank statements
  - **Method**: Reconcile against SoFi CSV exports monthly
  - **Success**: All transactions match within $0.01
- [ ] **Net worth calculation**: Assets - Liabilities = Net Worth
  - **Method**: Manual verification against known balances
  - **Success**: Formula produces correct result every time
- [ ] **Loan amortization**: Interest calculations match lender statements
  - **Method**: Compare calculated interest against loan servicer statement
  - **Success**: Interest within $0.01 of lender's calculation
- [ ] **Budget tracking**: Category totals match transaction sum
  - **Method**: Verify budget report totals against transaction list filtered by category
  - **Success**: Totals match exactly

### Testing Requirements

- **Unit Tests**: Test database models, loan calculations, budget math
- **Integration Tests**: Test CLI commands end-to-end with test database
- **CSV Import Tests**: Test SoFi CSV parsing with sample files
- **Encryption Tests**: Test encrypt/decrypt round-trip
- **Regression Tests**: Ensure existing features work after adding new ones

## Risks and Issues

### Key Risks

1. **SoFi CSV format changes**: SoFi may change their export format without notice
   - **Impact**: Medium
   - **Mitigation**: Defensive parsing with clear error messages; easy to update parser
2. **SimpleFIN Bridge availability**: SimpleFIN may not support SoFi or Fidelity 401k, or may have connectivity issues
   - **Impact**: Medium
   - **Mitigation**: CSV import fallback is always available for both SoFi and Fidelity; SimpleFIN is the primary but not the only path
3. **Browser scraping fragility**: SoFi's website layout or authentication flow may change, breaking the scraper
   - **Impact**: Medium
   - **Mitigation**: Scraper is experimental and not the primary data path; CSV import is the reliable fallback; DOM selectors are configurable
4. **Data loss**: SQLite database corruption or accidental deletion
   - **Impact**: High
   - **Mitigation**: Regular backups to `~/.local/share/finance/backups/`; git-versioned export
5. **Encryption key loss**: Losing passphrase means losing all data
   - **Impact**: High
   - **Mitigation**: Clear documentation; optional key backup hints; encryption is opt-in
6. **Scope creep**: Feature requests keep expanding the tool
   - **Impact**: Medium
   - **Mitigation**: Strict out-of-scope list; each phase is self-contained

### Current Issues

1. **No issues yet**: Project is in planning phase

## Notes

- The tool should be usable without any API keys or internet connection
- All data belongs to the user — no data leaves the machine
- The database file should be excluded from git (add to `.gitignore`)
- Consider adding a `finance export` command that produces a git-friendly JSON/YAML export for version control
- The tool name `finance` is short and memorable — check for conflicts with existing commands
- Follow the same directory pattern as `ssh-scripts/` and `screenshot-scripts/` in `.local/bin/`

## Revision History

| Version | Date | Changes |
| ------- | ---- | ------- |
| 1.0 | 2026-05-22 | Initial version — full project plan for personal finance CLI tool |
| 1.1 | 2026-05-22 | Refocused Phase 2: SimpleFIN API as primary data integration path, CSV import as fallback. Updated dependencies, budget, risks, and external services to reflect SimpleFIN-first approach. Removed Plaid references. |
| 1.2 | 2026-05-22 | Added unverified assumptions section to Phase 2 (SimpleFIN SoFi support, SoFi Invest CSV export). Added explicit test-and-verify step. Added SoFi Invest integration uncertainty risk. Updated External Dependencies with per-account CSV export status. |
| 1.3 | 2026-05-22 | Corrected 401k institution from SoFi Relay to Fidelity. Updated External Dependencies, Phase 2 Data Sources, Phase 4 heading/goal, and Risks to reflect Fidelity as the 401k provider. Added Fidelity CSV export as confirmed fallback. Noted SimpleFIN Fidelity 401k support as unverified. |
| 1.4 | 2026-05-22 | Added Alternative Data Sources section documenting SimpleFIN alternatives (Plaid, Buxfer, Teller API, etc.) with pricing and recommendations. Fixed duplicate "### Budget and" heading. |

---

_This project plan document should be updated as the project evolves. Keep it current to reflect the actual project status._
