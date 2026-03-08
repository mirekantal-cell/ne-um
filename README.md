# Zahradnikuna ekonomika (V1)

Webová aplikace pro přehled objednávek služeb, nákladů a výnosů.

## Stack

- Next.js (App Router, TypeScript)
- Supabase (Postgres + Auth)
- Vitest (unit/integration-like testy)
- Playwright (E2E skeleton)

## Funkce ve V1

- Přihlášení uživatele (e-mail + heslo přes Supabase Auth)
- CRUD objednávek
- Evidence zákazníků
- Náklady po objednávce
- Cenové nabídky (položky, výpočty, stav)
- Faktury (položky, výpočty, stav, úhrada)
- Vystavení faktury z cenové nabídky
- Notifikace k domluveným pracím (dnes/zítra), označení přečteno
- Vyhledání zákazníků k oslovení (dle neaktivity)
- Odeslání tipu na zákazníka do notifikací
- Generování webové vizitky pro zákazníka
- Plánování pravidelných zákazníků (1x týdně, 2x týdně, 1x měsíčně)
- Dashboard KPI: tržby, náklady, zisk, marže
- Trend po měsících + top služby/zákazníci
- CSV export objednávek dle filtrů

## API endpointy

- `GET/POST /api/orders`
- `GET/PATCH/DELETE /api/orders/:id`
- `POST /api/orders/:id/cost-items`
- `GET /api/dashboard?from&to`
- `GET /api/export/orders.csv?from&to&status`
- `GET/POST /api/customers`
- `GET/POST /api/quotes`
- `GET/PATCH/DELETE /api/quotes/:id`
- `GET/POST /api/invoices`
- `GET/PATCH/DELETE /api/invoices/:id`
- `POST /api/invoices/from-quote`
- `GET/POST /api/notifications`
- `PATCH /api/notifications/:id`
- `GET /api/customer-intelligence/search?q&inactive_days`
- `POST /api/customer-intelligence/notify`
- `POST /api/customer-intelligence/send-card`
- `GET/POST /api/recurring-plans`
- `PATCH/DELETE /api/recurring-plans/:id`

## Spuštění

1. Nainstalujte Node.js 20+.
2. Zkopírujte `.env.example` do `.env.local` a doplňte hodnoty Supabase.
   - Pro odkaz vizitky nastavte `NEXT_PUBLIC_APP_URL` (např. `https://app.vasedomena.cz`).
   - Pro obsah vizitky můžete doplnit `NEXT_PUBLIC_COMPANY_*` proměnné.
3. Nainstalujte závislosti:
   ```bash
   npm install
   ```
4. Spusťte migrace SQL v Supabase:
   - `supabase/migrations/20260308160000_init_orders_app.sql`
   - `supabase/migrations/20260308173000_add_quotes_and_invoices.sql`
   - `supabase/migrations/20260308190000_add_work_notifications.sql`
   - `supabase/migrations/20260308194000_extend_notifications_for_customer_system.sql`
   - `supabase/migrations/20260308202000_add_recurring_customer_plans.sql`
5. Spusťte aplikaci:
   ```bash
   npm run dev
   ```

## Vercel nasazení

1. V projektu na Vercelu nastavte:
   - Framework preset: `Next.js`
   - Root Directory: složka, kde je `package.json` (v tomto projektu je to root repa)
2. Zkontrolujte env proměnné:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `NEXT_PUBLIC_APP_URL` (finální doména/subdoména)
3. Pokud dáváte app na subdoménu (např. `app.vasedomena.cz`):
   - Přidejte doménu ve Vercelu (`Project -> Settings -> Domains`)
   - V DNS nastavte CNAME `app` -> `cname.vercel-dns.com`
   - Po propagaci DNS upravte `NEXT_PUBLIC_APP_URL` na subdoménu a proveďte redeploy

## Testy

```bash
npm run test
npm run test:e2e
```
