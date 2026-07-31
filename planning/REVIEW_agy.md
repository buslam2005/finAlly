# Comprehensive Architectural & Specification Review: FinAlly AI Trading Workstation (`PLAN.md`)

**Reviewer:** Antigravity (AGY) Agentic Coding Assistant  
**Date:** July 31, 2026  
**Target File:** [`PLAN.md`](file:///Users/andrewlam/Documents/pm/finally/planning/PLAN.md)  
**Overall Assessment:** **Ready for Full Stack Implementation — High Quality Specification with Critical Edge Case Safeguards**

---

## 1. Executive Summary

The `PLAN.md` specification for **FinAlly (Finance Ally)** is an exemplary design document for a data-dense, agentic AI trading workstation. The single-container architecture pairing a Next.js static export (`output: 'export'`) with a FastAPI backend and volume-mounted SQLite database offers an ideal balance of simplicity, portability, and zero-CORS developer experience.

The design effectively integrates:
- Server-Sent Events (SSE) for streaming tick updates.
- An abstracted market data layer (GBM Simulator vs. Polygon/Massive REST API).
- Agentic natural-language trading via LiteLLM/OpenRouter with structured outputs.
- Instant market order execution with automated P&L tracking and heatmap visualizations.

This review provides detailed architectural analysis, edge-case risk evaluations, and actionable recommendations to ensure seamless implementation across the database, backend services, frontend components, and deployment pipelines.

---

## 2. Key Architectural Strengths

1. **Unified Single-Port Deployment (§3, §11)**
   - Mounting static Next.js export assets directly inside FastAPI eliminates multi-container proxy overhead, CORS configuration errors, and port conflict issues for end users.

2. **Abstracted Market Data Subsystem (§6)**
   - The strategy pattern dividing `GBMSimulator` and `MassiveDataSource` behind a uniform `MarketDataSource` interface and thread-safe `PriceCache` maintains clean separation of concerns and facilitates offline/mock development.

3. **Resilient Real-Time Push with SSE (§2, §6, §10)**
   - Server-Sent Events (SSE) over HTTP via `/api/stream/prices` avoids the state management complexity of WebSockets while offering automatic browser-native reconnection via `EventSource`.

4. **Deterministic LLM Mocking for Testing (§5, §9, §12)**
   - The inclusion of `LLM_MOCK=true` allows fast, offline, zero-cost E2E testing with Playwright without relying on external LLM provider availability or API quotas.

---

## 3. Critical Technical Recommendations & Risk Mitigation

### 3.1 Database & Concurrency Safeguards (§7)
- **SQLite Concurrency & WAL Mode:**
  - **Issue:** Background tasks (30-second portfolio snapshots), instant trade endpoints (`POST /api/portfolio/trade`), and async LLM action executions perform concurrent database writes. Under standard SQLite rollback journal mode, concurrent writes trigger `sqlite3.OperationalError: database is locked`.
  - **Action:** Upon initial database connection, execute PRAGMA configuration directives and set a busy timeout:
    ```sql
    PRAGMA journal_mode = WAL;
    PRAGMA synchronous = NORMAL;
    PRAGMA busy_timeout = 5000;
    ```
- **Zero-Quantity Position Cleanup:**
  - **Issue:** When a user executes a SELL trade clearing 100% of a holding, leaving `quantity = 0.0` in the `positions` table causes visual bugs (0-size boxes or rendering errors) in the D3/Recharts treemap heatmap.
  - **Action:** Enforce strict cleanup logic in trade execution:
    ```python
    if new_quantity <= 0:
        await db.execute("DELETE FROM positions WHERE user_id = ? AND ticker = ?", (user_id, ticker))
    ```
- **Initial Baseline Portfolio Snapshot:**
  - **Issue:** The P&L line chart queries `portfolio_snapshots`. On initial database creation, this table is empty until 30 seconds elapse or a trade is executed, resulting in empty chart states.
  - **Action:** During database seeding (`db/init.py`), write an initial seed snapshot (`total_value = 10000.0`, `recorded_at = created_at`).

---

### 3.2 API Engine & Price Synchronization (§6, §8)
- **Dynamic Ticker Subscriptions:**
  - **Issue:** When a user or LLM adds a new ticker to the watchlist (`POST /api/watchlist` or LLM `watchlist_changes`), the ticker must immediately populate in `PriceCache`. If a trade is executed immediately after adding a new ticker, `PriceCache` might throw a key error or return `None`.
  - **Action:** Ensure `POST /api/watchlist` and LLM action handlers explicitly trigger `market_source.ensure_ticker(ticker)` to populate initial pricing into `PriceCache` before completing the response.
- **Precision Floating Point Rounding:**
  - **Issue:** Fractional share quantities and monetary calculations in Python can introduce binary floating-point artifacts (e.g., `$9999.999999999998` cash balance).
  - **Action:** Enforce explicit decimal rounding on all financial transactions: `round(cash_balance, 2)` for currency and `round(quantity, 4)` for position share counts before persisting to SQLite.

---

### 3.3 LLM Integration & Structured Output Reliability (§9)
- **LLM Error Handling & Fallback:**
  - **Issue:** API timeouts, rate limits, or invalid JSON output from OpenRouter/Cerebras can break the `/api/chat` endpoint.
  - **Action:** Wrap the LLM call with explicit try/except blocks. On structured JSON parsing failure, retry once with a formatting prompt, or return a graceful error message response while preserving chat state.
- **Action Schema Parity:**
  - **Issue:** Failed LLM trades (e.g., insufficient cash) must be rendered cleanly alongside successful trades in the UI.
  - **Action:** Adhere strictly to the specified schema in `chat_messages.actions`, annotating every action with `status` (`"executed"` or `"rejected"`) and `reason` when rejected.

---

### 3.4 Frontend UX & State Resilience (§10)
- **Development Proxy Configuration:**
  - **Issue:** During frontend development (`npm run dev` on port 3000), API requests directed to `/api/*` fail due to port mismatch with FastAPI (`localhost:8003`).
  - **Action:** Add relative API proxies in `frontend/next.config.js`:
    ```javascript
    /** @type {import('next').NextConfig} */
    const nextConfig = {
      output: 'export',
      async rewrites() {
        return [
          {
            source: '/api/:path*',
            destination: 'http://127.0.0.1:8003/api/:path*',
          },
        ];
      },
    };
    ```
- **SSE Buffer Limits for Sparklines:**
  - **Issue:** Unbounded array accumulation of streaming prices for sparkline charts can cause memory consumption growth during extended user sessions.
  - **Action:** Limit accumulated in-memory sparkline price arrays to the most recent 100 data points per ticker in client state.
- **SSE Disconnect/Reconnect State Resync:**
  - **Issue:** If the browser loses network connection briefly, missed SSE tick events could leave client-side prices out of sync with the backend.
  - **Action:** Attach an `onopen` listener to `EventSource` that re-fetches `GET /api/watchlist` and `GET /api/portfolio` whenever connection resumes.

---

### 3.5 Docker & Router Ordering (§11)
- **FastAPI Static Route Order:**
  - **Issue:** Mounting static assets at the root path (`/`) before registering API routes will cause FastAPI to intercept `/api/*` endpoints and return 404 HTML pages.
  - **Action:** Register all REST routers (`/api/portfolio`, `/api/watchlist`, `/api/chat`) and SSE endpoints (`/api/stream/prices`) BEFORE mounting the static frontend handler:
    ```python
    # API endpoints first
    app.include_router(api_router, prefix="/api")
    
    # Static files mount LAST as fallback
    app.mount("/", StaticFiles(directory="static", html=True), name="static")
    ```

---

## 4. Implementation Checklist

| Subsystem | Requirement | Status / Action |
|---|---|---|
| **Market Data** | Abstract `MarketDataSource`, `PriceCache`, SSE `/api/stream/prices` | Verified / Implemented |
| **Database** | SQLite lazy init, WAL mode, initial 10k baseline snapshot | Ready for DB init module |
| **Portfolio** | Trade execution engine, market orders, fractional shares | Ready for backend API routes |
| **LLM Copilot** | OpenRouter Cerebras integration, JSON schema parser, mock mode | Ready for chat engine |
| **Frontend UI** | Static Next.js export, dark terminal theme, heatmap, sparklines | Ready for Next.js layout |
| **Packaging** | Multi-stage Dockerfile, `start_mac.sh`, `stop_mac.sh` | Ready for containerization |

---

## 5. Conclusion

The `PLAN.md` specification is comprehensive, elegant, and production-ready. Incorporating the technical recommendations above will prevent concurrency bottlenecks, guard against UI edge cases, and deliver an outstanding agentic trading workstation experience.
