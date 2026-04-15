# NF Foam Expansion Calc — V4

National Foam expansion ratio and ¼ drain volume calculator for two samples.
Hosted on Cloudflare Pages.

---

## Cloudflare Setup

### 1. Create Cloudflare Pages Project

1. Push this repo to GitHub.
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**
3. Select your repo. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/` (root)
4. Click **Save and Deploy**

---

## Calculations

- **Expansion** = Container Volume (mL) / (Sample Weight − Tare Weight)
- **¼ Drain Volume (mL)** = (Sample Weight − Tare Weight) / 4
- **Avg Expansion** = Average of both sample expansion ratios
- All results shown to 5 decimal places

---

## Default Values

| | Container Vol (mL) | Tare Wt (g) |
|---|---|---|
| Sample 1 | 1577 | 659 |
| Sample 2 | 1572 | 660 |

---

## Version History

| Version | Notes |
|---------|-------|
| V4 | ¼ drain vol unit corrected to mL; 5 decimal precision; single avg expansion display |
| V3 | Previous release |
