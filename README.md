<p align="center"><img src="assets/MarginMeter_App_Icon.png" alt="MarginMeter logo" width="140"></p><h1 align="center">MarginMeter — Meesho, AJIO, Flipkart & Snapdeal Profit Calculator for Indian Sellers</h1>

**Free Meesho + AJIO + Flipkart + Snapdeal profit calculators in one software.**
Calculate the right listing price, wrong/defective price, AJIO invoice price, Flipkart bank settlement,
margin, GST, return loss and real profit per order — before you list, not
after you lose money.

**▶ Use it free in your browser (mobile friendly, no login, no install):**
**https://kishan-kotadiya.github.io/MarginMeter/**

**⬇ Download MarginMeter for Windows (EXE):**
https://github.com/Kishan-Kotadiya/MarginMeter/releases/download/v1.5.0/MarginMeter.Setup.Tauri.exe
(small ~3.4 MB installer, works offline)

![MarginMeter Meesho calculator](screenshots/marginmeter-meesho-generic-all-filled.png)
![MarginMeter AJIO calculator](screenshots/marginmeter-ajio-generic-all-filled.png)

---

## Why MarginMeter?

Indian marketplace sellers lose money quietly: returns, RTO, ad cost,
discounts and GST eat the profit that looked fine on paper. MarginMeter
puts every cost into one calculation and **generates the selling price you
need** for your target profit — for Meesho, AJIO, Flipkart and Snapdeal, the marketplaces
where pricing rules are completely different.

- ✅ **Meesho pricing calculator** — Normal price + Wrong/Defective price
- ✅ **AJIO margin calculator** — Fixed Intake Margin & Intake Margin + SCM
- ✅ **Snapdeal profit calculator** — Ads Facilitation 10%, weight-slab forward/reverse logistics, COD collection fee, TCS, bank settlement (Seller TP)
- ✅ **Flipkart settlement calculator** — seller tier fixed fee, forward + reverse (return) logistics, bank settlement
- ✅ **Automatic GST** by product category + selling price (government slabs)
- ✅ Returns, RTO-style loss, repackaging, ad cost, packaging — all counted
- ✅ Works in **mobile browser**, desktop browser and as a Windows app
- ✅ **100% free, no login, no account, no ads, works offline**
- ✅ Your data stays on your device — local backup file, no cloud, no server
- ✅ Light / Auto / Dark theme, History, Saved Presets, Pricing Guide

## Use in browser (phone or computer)

Open **https://kishan-kotadiya.github.io/MarginMeter/** in any browser —
Chrome, Safari, Edge, Firefox. It is a single HTML file (`index.html`),
fully responsive for mobile screens, and after the first load it also
works offline. You can also download `index.html` and open it directly.

1. Enter your **company name** in the popup.
2. Choose **Meesho**, **Flipkart**, **Snapdeal** or **AJIO** at the top.
3. Select **what you are selling** — GST is applied automatically.
4. Fill your costs, or tap **Load generic example** to see a filled demo.
5. Read your generated prices and profit instantly. Save presets, check
   history, print the report, or export a local backup file.

## Download for Windows

Direct download:
**https://github.com/Kishan-Kotadiya/MarginMeter/releases/download/v1.5.0/MarginMeter.Setup.Tauri.exe**

- **`MarginMeter Setup Tauri.exe`** ⭐ recommended — fast Rust/Tauri build, ~3.4 MB
- All versions: [Releases](https://github.com/Kishan-Kotadiya/MarginMeter/releases)

The installer is currently unsigned, so Windows SmartScreen may show
"Windows protected your PC" → click **More info → Run anyway**.

## Meesho Profit Calculator — how it works

Enter manufacturing cost, outer packaging cost, ad cost per order, return
rate, return shipping, repackaging price, target profit, base discount and
flash discount. MarginMeter generates:

- **Normal Listing Price** — price for normal orders
- **Wrong/Defective Price** — lower price that still protects profit when
  returns drop
- **Estimated average profit** after returns

Meesho adds base + flash discount together (e.g. 10% + 5% = 15% total), and
the calculator follows the same rule. The core formula solves the selling
price from your target profit:

```
Effective price needed = (1 + GST) × ((target + return% × return loss) / (1 − return%)
                                      + manufacturing + packaging + ad cost)
Listing price = ceil(effective price / (1 − base discount − flash discount))
```

**Generic example** (demo values only): manufacturing ₹499, packaging ₹12,
ads ₹85, returns 12%, return shipping ₹145, repackaging ₹18, target ₹120,
base 10%, flash 5%, garments GST 5% → **Normal ₹949, Wrong/Defective ₹915**,
average profit ≈ ₹120.

## AJIO Profit Calculator — how it works

First box asks **which margin model you have**:

| Model | Intake margin | Forward Shipping | Return Shipping |
|---|---|---|---|
| **Fixed Intake Margin** | 38% | ₹0 | ₹0 |
| **Intake Margin + SCM** | 20% | ₹95 / item | ₹75 / item |

SCM shipping charges carry **18% GST** (forward ₹95 + ₹17.10 = ₹112.10 cash
deducted; return ₹75 + ₹13.50 = ₹88.50), shown separately in the breakdown
with an ITC-recoverable note. In the SCM model, small tick boxes let you
edit the shipping prices if your agreement differs.

Fields include MRP, **Base Discount (Trade Discount)**, **Sale Discount**
(the extra discount AJIO asks sellers to give during big sales),
manufacturing cost, outer packaging, ad cost per order and repackaging
price. Results show customer price, **invoice price**, profit if kept and
loss if returned:

```
Customer price = MRP × (1 − Base Discount) × (1 − Sale Discount)
Invoice price  = Customer price × (1 − margin × (1 + GST))
```

**Generic example** (demo values only): MRP ₹2,499, base discount 50%, sale
discount 10%, Fixed Intake Margin 38%, manufacturing ₹499 → customer price
₹1,124.55, invoice ₹675.85, profit if kept ₹114.85.

## Flipkart Profit Calculator — how it works

Choose your **seller tier** (Bronze / Silver / Gold / Diamond), category and
product. Fixed charges are locked automatically from the tier + product, and
GST is applied automatically by category + selling price. Enter
manufacturing cost, packaging, ad cost, return rate, repackaging and target
profit — MarginMeter generates the **listing price**, customer price after
promotion, **bank settlement** if delivered, estimated profit after returns,
and loss on one return.

Return (reverse logistics) uses the **highest National rate** for the weight
and order-value slab, so a far-away return does not surprise you — for
apparel up to 0.5 kg that is ₹197 (order up to ₹500), ₹225 (₹501–₹1,000)
and ₹236 (above ₹1,000), plus GST on the reverse fee and the fixed fee.
TCS/TDS are shown as recoverable credits, not final costs. All example
values are generic demo numbers (manufacturing ₹499) — enter your own costs.

## Automatic GST by category

No need to remember GST slabs. Select what you are selling — Garments,
Footwear, Jewellery, Electronics, Cosmetics, Bags, Furniture, Toys,
Grocery, Books and 25 e-commerce categories from the government GST rate
schedule — and MarginMeter applies the correct GST automatically, including
the apparel/footwear rule: **selling price up to ₹2,500 → 5% GST, above
₹2,500 → 18% GST**. Choose **Other** to enter your own GST % manually.
The GST box stays locked for named categories so it cannot be changed by
mistake. Always confirm the exact slab for your HSN code with your CA.

## Features

- Meesho + AJIO + Flipkart + Snapdeal calculators, same clean format, 2×2 dialog boxes
- Calculator / History / Saved Presets / Pricing Guide for all platforms
- Company name popup, company shown in history, presets, print and backup
- Generic example button fills every value (manufacturing ₹499 in both)
- Local backup: Export opens the Windows file save dialog — choose any
  folder or pen drive; one backup covers Meesho + AJIO + Flipkart + Snapdeal data
- Print-ready pricing report
- Premium typography (Plus Jakarta Sans + Inter), light/auto/dark theme
- No login, no telemetry, no internet needed, zero recurring cost

## Screenshots

| Meesho | AJIO |
|---|---|
| ![Meesho GST category](screenshots/marginmeter-meesho-category-gst-light.png) | ![AJIO layout](screenshots/marginmeter-ajio-2x2.png) |
| ![Meesho mobile](screenshots/marginmeter-meesho-narrow.png) | ![AJIO mobile](screenshots/marginmeter-ajio-narrow.png) |

![Company popup](screenshots/marginmeter-company-popup-light.png)
![AJIO SCM breakdown](screenshots/marginmeter-ajio-scm-breakdown-gst.png)

## Build from source

- **Browser version:** just open `index.html` — single file, no build step.
- **Windows:** download the full source package [marginmeter-github.zip](https://github.com/Kishan-Kotadiya/MarginMeter/releases/download/v1.5.0/marginmeter-github.zip) from the [Releases](https://github.com/Kishan-Kotadiya/MarginMeter/releases) page — it contains the Tauri desktop source and build files. Or run
  the GitHub Actions workflow *Build Windows Installer (Rust + Tauri)*.


## Coming Soon

Other platforms coming soon — Amazon, Myntra and more seller
calculators are planned. Currently available: **Meesho + AJIO + Flipkart + Snapdeal**.

## Sarangi Attire Signature font

The brand display font **Sarangi Attire Signature** is included in
[`fonts/`](fonts/) as TTF, OTF and WOFF2 (basic Latin A–Z, a–z, 0–9 and
selected punctuation), with a specimen preview image.

![Sarangi Attire Signature specimen](fonts/SarangiAttireSignature_Specimen.png)

## Keywords

Meesho profit calculator · AJIO profit calculator · Flipkart profit calculator · Meesho price calculator ·
AJIO margin calculator · Flipkart settlement calculator · Flipkart seller calculator · seller pricing calculator India · e-commerce profit
calculator · margin calculator · Meesho seller calculator · AJIO seller
calculator · listing price calculator · return loss calculator · GST
calculator for sellers

## Disclaimer

MarginMeter is a calculation tool, not tax or business advice. Marketplace
charges, margin models and GST slabs can change and may differ by seller
agreement and HSN code. Verify final prices with your marketplace panel and
your CA. All example values in the app are generic demo numbers.

## License & Author

MIT License — free to use, copy and modify. See [LICENSE](LICENSE).

**MarginMeter by Sarangi Attire**
**Founder: Kishan Kotadiya**
