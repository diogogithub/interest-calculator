# Simple Interest Calculator

A static, client-side calculator for fixed-term deposits, savings accounts and cash-interest products.

## Run locally

```bash
python3 -m http.server 8000
```

Open `http://127.0.0.1:8000/` from this repository directory.

## Scope

- No backend.
- No external dependencies.
- Light theme by default, optional dark mode.
- PT/EN language toggle.
- Compares two offers with the same principal and tax rate.
- Each offer can have its own start date and end date.
- Supports interest credited at maturity, daily, monthly, quarterly or annually.
- Supports optional periodic top-ups, including daily top-ups.
- Chart toggle for showing or hiding net accrued interest before it is paid/credited.
- Shows both final value and annualized net return, which helps when offers have different terms.
- Exports the comparison table as CSV.

This is a planning calculator, not a bank statement validator. Banks may use specific value dates, rounding, weekend/business-day rules and product-specific tax handling.

## Licence

MIT. See `LICENSE`.

## Live version

The canonical deployment is [diogo.site/apps/interest/](https://diogo.site/apps/interest/).
GitHub Pages can also deploy the repository as a static mirror.
