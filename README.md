# XAUUSD Pressure Scanner V1 — Background Version

This version includes a Netlify scheduled function so the scanner runs server-side every 5 minutes even when your laptop/browser is closed.

## Required Netlify environment variables

- TWELVEDATA_API_KEY
- SUPABASE_URL
- SUPABASE_SERVICE_ROLE_KEY
- APP_TIMEZONE=Europe/London
- DEFAULT_SYMBOL=XAU/USD

## Supabase

Run `supabase/schema.sql` in Supabase SQL Editor if not already done.

## Background schedule

The scan function is scheduled in `netlify.toml`:

```toml
[functions."scan"]
  schedule = "*/5 * * * *"
```

This means Netlify runs the scanner every 5 minutes from its servers.

## Manual test links

- `/api/scan`
- `/api/status`
- `/api/history`
- `/api/settings`

After deploy, go to Netlify → Logs & metrics → Functions → scan. You should see scheduled invocations appear roughly every 5 minutes.
