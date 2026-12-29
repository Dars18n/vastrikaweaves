# Catalogue report — generated 2026-12-29

Source: `Details_for_website.xlsx` · **346 sarees in the sheet** · **48 shown on the site** · 69 sold (hidden) · 1 shown as “Price on request” (no selling price in the sheet) · 48 with photos

## Counts per category (sarees currently shown)

### Fabric
| Master | Sub-category | Count |
|---|---|---|
| **Cotton** | | **11** |
| | Cotton | 5 |
| | Linen Cotton | 2 |
| | Muga Cotton | 0 |
| | Mull Cotton | 3 |
| | Kolkata Cotton | 0 |
| | Khadi Cotton | 1 |
| | Linen | 0 |
| | Kalyani Cotton | 0 |
| | Tissue Cotton | 0 |
| **Silk** | | **34** |
| | Pure Silk | 9 |
| | Soft Silk | 13 |
| | Tissue Silk | 2 |
| | Kora Silk | 3 |
| | Kosa Silk | 0 |
| | Kota Silk | 0 |
| | Dola Silk | 1 |
| | Mashru Silk | 0 |
| | Mysore Silk | 0 |
| | Gajji Silk | 0 |
| | Pashmina Silk | 0 |
| | Mangalgiri Silk | 0 |
| | Zula Silk | 0 |
| | Viscous Silk | 0 |
| | Khadi Silk | 2 |
| | Other Silk | 4 |
| **Chanderi** | | **0** |
| | Chanderi | 0 |
| | Chanderi Cotton | 0 |
| **Georgette & Chiffon** | | **1** |
| | Georgette | 0 |
| | Chiffon | 0 |
| | Chinon | 1 |
| | Organza | 0 |
| **Satin & Synthetic** | | **1** |
| | Satin | 1 |
| | Polyester | 0 |
| **Silk Blend** | | **1** |
| | Silk Cotton | 1 |

### Occasion collections (a saree can sit in several)
| Collection | Count |
|---|---|
| Everyday Wear | 0 |
| Office Edits | 23 |
| Wedding | 15 |
| Festive | 41 |
| Premium | 11 |
| Party | 17 |
| Heritage Handlooms | 3 |
| Bridal Couture | 10 |

### Occasion wear (Daily / Office / Festive / Wedding / Premium Heritage)
| Group | Type | Count |
|---|---|---|
| **Daily Wear** | | |
| | Mulmul Cotton | 3 |
| | Printed Cotton | 5 |
| | South Cotton | 1 |
| **Office Wear** | | |
| | Linen | 0 |
| | Linen Cotton | 2 |
| | Maheshwari | 1 |
| **Festive Wear** | | |
| | Chanderi | 0 |
| | Silk Blend | 1 |
| | Tissue Sarees | 2 |
| **Wedding Wear** | | |
| | Banarasi | 3 |
| | Paithani | 7 |
| | Kanjivaram | 0 |
| **Premium Heritage** | | |
| | Handloom Sarees | 7 |
| | Pure Silk | 9 |
| | Artisan Collections | 11 |

### Colour
| Colour | Count |
|---|---|
| Red | 3 |
| Maroon | 1 |
| Pink | 2 |
| Peach | 0 |
| Orange | 2 |
| Yellow | 2 |
| Mustard | 0 |
| Green | 2 |
| Bottle Green | 0 |
| Pista Green | 0 |
| Peacock Green | 0 |
| Blue | 4 |
| Navy Blue | 1 |
| Sky Blue | 0 |
| Teal | 0 |
| Purple | 0 |
| Lavender | 0 |
| Black | 27 |
| White | 1 |
| Cream | 1 |
| Beige | 0 |
| Golden | 0 |
| Silver | 0 |
| Brown | 1 |
| Grey | 1 |

### State (“Pride of …”)
| State › craft | Count |
|---|---|
| Karnataka › Ilkal | 3 |
| Maharashtra › Jijamata | 2 |
| Maharashtra › Paithani | 3 |
| Uttar Pradesh › Kora Silk | 3 |

## How occasions were assigned

- sheet code: 132 sarees
- sheet numbers: 54 sarees
- SKU prefix: 157 sarees
- derived from fabric: 3 sarees

## Things to check with the client

- **All 4 sarees that have photos / are marked “Shared for website” have no selling price** (FW-PSSIL-RED-184, FW-SIL-ORN-192, FW-SIL-GRN-193, PW-SIL-ORG-300). They will show “Price on request” until a price is entered.
- **Occasion balance:** 10 of 48 sarees fall in *Festive* because most SKUs carry the FW code. Only rows with a code/number of their own can move to other collections — update the *Category* column in the sheet to rebalance.
- **Update sheets:** 7 file(s) in tools/source/updates — 76 sarees updated, 8 added; 46 priced at cost × 1.0. Their “Price” column is the cost price and is not shown.
- **Photos only:** 229 sarees have no photo yet and are hidden from the site (run with `--show-without-photos` to show them).
- **Prices:** 170 rows have no “Selling Price” — shown as *Price on request* with an enquire button (run with `--hide-unpriced` to hide them instead).
- **Selling-price column is headed “200%” but is about 1.51× the cost price** (e.g. ₹1999 → ₹3144). The site uses the Selling Price column as written; the cost price is never published.
- **“Speciality” column looks filled-down:** 20 rows say *Kanjivaram* on cotton/Paithani sarees. Those were ignored for the weave label (not used as a filter).
- **Photos:** only sarees marked *Pictures = Done* have photos; name each file after the SKU (e.g. `assets/img/products/FW-KOSIL-ORN-197.jpg`). Until then a branded placeholder shows.
- **Descriptions:** only rows with text in *Saree Description* use it; all others get a short factual line built from fabric, colour and craft.
- **Stock:** each SKU is treated as a single piece (stock 1 → “Only 1 left”). Change `stock` if a SKU has more.
- **Spelling fixed in labels:** “Bridle Couture” → *Bridal Couture*; fabric spellings merged (Mul/Mull, Muga/Moga, Cotton Linen/Linen Cotton, Viscous/Viscose, Polyster).
- **Generic “Silk”** fabric is shown as *Other Silk* (not “Pure Silk”) so no purity is claimed without proof.
- **Sample cards:** 75 placeholder cards (one per category) are in `window.SAMPLE_CARDS`. Setting `sampleCards` in `assets/js/data/site.js`: `selected` (default) = shown after the real sarees when that exact category is ticked, and always when it has no stock; `empty` = only when there is no stock; `off` = never. Switch to `empty` or `off` before launch.
- **Occasion wear is derived from the sheet data** (fabric, craft and name keywords, e.g. Mull Cotton → Mulmul Cotton, Maheshwari in the name → Maheshwari). The client table says “Banasari”; the site shows *Banarasi*. Sarees that match none of the 15 types (about a quarter) simply do not appear under Occasion Wear.
- **Categories the client listed but with 0 sarees right now** are hidden in the filters until stock arrives: Muga Cotton, Kolkata Cotton, Linen, Kalyani Cotton, Tissue Cotton, Kosa Silk, Kota Silk, Mashru Silk, Mysore Silk, Gajji Silk, Pashmina Silk, Mangalgiri Silk, Zula Silk, Viscous Silk, Chanderi, Chanderi Cotton, Georgette, Chiffon, Organza, Polyester.

### Colour mapped by judgement (please confirm) (16)
- “Soft green” → Green
- “Gray” → Grey
- “Off white” → Cream
- “Jambala” → Purple
- “Peacock Shade” → Peacock Green
- “Green Blue” → Teal
- “Peacock blue with blue border” → Teal
- “Peacock blue” → Teal
- “Parrot Green” → Green

### Fabric guessed from SKU (cell empty/unknown) (5)
- FW-CT-BLU-080 “Elegant Fancy Modal Banasari Jari with Jhallar” → Cotton › Cotton
- FW-SIL-YEL-274 “Ikat Pochampalli” → Silk › Other Silk
- FW-CT-RED-307 “Kanchi cotton Checked” → Cotton › Cotton
- FW-KATSIL-BLK-334 “Semi Katan Silk Saree” → Silk › Other Silk
- FW-DYBLSIL-BLK-347 “Banarasi Warm Dybal Silk Saree” → Silk › Other Silk

### State category not recognised (1)
- FW-KS-BLK-092: Pride of Gujarat Patola Weaving
