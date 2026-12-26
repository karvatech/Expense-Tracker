# Expense tracker: design and plan

Approved 2026-12-24.

## Intent

A personal expense tracker that several people can use on one deployment, each seeing only their own data.

**Goals:** register, login, logout, password reset; expense CRUD with search, filters, sorting, pagination; categories; monthly budgets with overspend warnings; dashboard; CSV export; loading, empty and error states; mobile and dark mode.

**Not now:** recurring expenses, receipt uploads, CSV import, exchange rates.

**Must never happen:** one user reading or changing another user's data; adding amounts of different currencies together.

## Approaches

| Question | Picked | Rejected |
|---|---|---|
| Currencies | One shown at a time, no conversion (user's choice) | Convert to a home currency: needs a rate source. Single currency: loses per-expense choice |
| Hosting | API serves the built React app from one origin | Separate origins: needs CORS and `SameSite=None` cookies |
| Backend shape | One API project plus tests | Three layers as in the prototype: they already formed a reference cycle |
| Isolation | EF global query filter on the user's ID, plus composite foreign keys | A `Where` in each query: one omission leaks data |

## Rules

- Money is `decimal(18,2)`; amounts are 0.01 to 999,999,999,999.99 with at most two decimals.
- Expense: amount, currency, date, category, payment method, optional note (500).
- Category names are unique per user. A category with expenses cannot be deleted (409). Deleting an unused one removes its budgets.
- A budget is unique per category, month and currency. Warning at 80% spent, over above 100%.
- Another user's record returns 404, never 403.
- Auth cookie: `HttpOnly`, `Secure`, `SameSite=Strict`. Every write needs an anti-forgery token.
- Lockout after 5 failures for 15 minutes; auth endpoints limited per IP.
- Login and forgot-password do not reveal whether an account exists.
- Reset links use the configured public URL, never the request's Host header.
- CSV cells starting with `=`, `+`, `-` or `@` are prefixed with `'`.
- Production start fails without a mail server and public URL, rather than logging reset links.
- Look: one deep green accent, Inter, no gradients or glass.

## Plan

Constraints: .NET 10, SQL Server, npm, React Router, shadcn-admin (MIT) components.

1. **Auth.** `backend/ExpenseTracker.Api`: Identity, `AuthController`, security headers, rate limits, Serilog, health checks. Tests: cookie flags, missing anti-forgery token gives 400, lockout, reset flow, rate limit.
2. **Expenses.** `ExpensesController`. Tests: user A gets 404 on read, update and delete of user B's expense, cannot use B's category, filters, paging, validation.
3. **Categories and budgets.** Tests: duplicates 409, in-use delete 409, spent counts only the matching month and currency, isolation.
4. **Dashboard and export.** Tests: currencies never mix, trend fills empty months, CSV neutralising and quoting.
5. **Frontend.** `frontend/`: API client, auth pages, dashboard, expenses, categories, budgets. Vitest for logic, Playwright for the main journey.
6. **Deploy readiness.** Key Vault settings and README steps.

### Inputs most likely to bite

1. Session changes in another tab: a write must still carry a valid anti-forgery token.
2. A page number past the end after deleting: return an empty page with the right total.
3. Search text containing `%` or `_`: matched literally.
4. An amount with three decimals: rejected, not silently rounded.
5. "Today" near midnight: the browser's local date is used, not UTC.
