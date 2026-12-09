# Market Analysis (CMA): setup

Buyer and seller CMAs built from a NorthstarMLS export, in Anderson Realty branding. It uses the same setup as the hub and the order tracker: a single HTML page on GitHub Pages, with each CMA saved to OneDrive.

## 1. Create the repo

1. On GitHub, create a new public repository named `cma`
2. Upload everything in this folder: `index.html`, `SETUP.md` and the `img` folder (with `logo-white.png`, `logo-navy.png`, `ben.jpg`, `icon.png`)
3. **Settings**, then **Pages**: set the source to the `main` branch, root folder, and **Save**

## 2. Register the redirect URI in Azure (one time)

The CMA page reuses the order tracker's Microsoft app registration (client ID `89d0320b-597e-4405-8ccd-7beeb8e25566`), so its address has to be added as an allowed redirect.

1. Go to https://portal.azure.com, then **Microsoft Entra ID**, then **App registrations**
2. Open the registration with client ID `89d0320b-597e-4405-8ccd-7beeb8e25566`
3. **Authentication**: under *Single-page application*, click **Add URI**
4. Enter `https://bgoheen.github.io/cma` and **Save**

## 3. Use it

1. Open https://bgoheen.github.io/cma and click **Connect OneDrive**
2. In the MLS, select the subject and comparables and export them with your CMA export (tab- or comma-separated)
3. Click **Import MLS export**. The first active listing becomes the subject; change it on **Price and wording** or with **Make this the subject** on a home
4. **Homes** tab: every home is a card. Drag a photo onto a card, or click a card and paste (in the MLS, right-click a photo and choose **Copy Image**). The panel on the right edits the selected home and its adjustment overrides
5. **Adjustments** tab: rates across the top and every home side by side; type into any box and the adjustments recalculate
6. **Price and wording** tab: client name, price overrides, the written paragraphs and optional pages. Gray text and numbers are calculated; typing replaces them
7. **Save PDF** opens the report preview and the print dialog. Choose **Save as PDF**. In Safari, under **Show Details**, check **Print backgrounds** and uncheck **Print headers and footers**

## How the price is calculated

- Each comparable is adjusted to match the subject using the rates in **Adjustment rates** (rounded to the nearest $100). Any single adjustment can be overridden in that comp's section, and there is an "Other" line for anything else
- Only sold homes carry weight. Each one is weighted by 1 ÷ (its total adjustment, ignoring plus or minus, + the weight floor). Smaller adjustments mean a closer match and more weight. The floor (default $10,000) keeps a comp with almost no adjustment from taking over
- Likely price: the weighted average, rounded to the nearest $500
- Range: the adjusted prices of the sold homes, dropping the highest and lowest when there are four or more, rounded to the nearest $1,000
- Pending and active homes are shown for context with no weight. If no homes have sold, all comps are weighted the same way so there is still a figure

## Data

Each CMA is saved to OneDrive as its own file, photos included:

```
/RealEstateHub/CMA/<address>-<date>.json
```

It saves automatically about a second after each change. **Open** lists every saved CMA. A copy of the current CMA is also kept in the browser. OneDrive keeps version history for each file.

## Settings at the top of the script in index.html

- `APP_REDIRECT_URI`: must match the URL registered in Azure
- `CMA_FOLDER`: where CMAs are saved in OneDrive
- `AGENT`: name, contact details, the bio and the opening quote
- `DEFAULT_RATES`: starting adjustment rates for new CMAs
- `DISCLAIMER` and `PRICING_FACTS`: boilerplate text
