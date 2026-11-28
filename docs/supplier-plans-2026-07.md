# Private electricity supplier plans (Israel)

Source: Ministry of Energy and Infrastructure press release, "רפורמת החשמל מסכמת עוד שנה מוצלחת…", published 14.01.2026, updated 15.07.2026. URL: https://www.gov.il/he/pages/news-140126

The dashboard's "Supplier plans" card uses these offers, coded in [`tariffs/plans.json`](../tariffs/plans.json). All discounts are off the IEC rate. "Smart meter" plans apply only inside the stated hours, Sunday to Thursday (א–ה).

When supplier offers change, update [`tariffs/plans.json`](../tariffs/plans.json) and record the new offers and source date in a dated note. Use the [July 2026 IEC tariff sheet](reference/tariffs/iec-electricity-tariffs-2026-07.pdf) for the baseline in this snapshot.

## IEC baseline tariffs (from 1 July 2026, incl. 18% VAT)

Source: [IEC English tariff sheet](reference/tariffs/iec-electricity-tariffs-2026-07.pdf) (tariff update 1726).

- **Flat residential rate:** 63.52 ag/kWh (₪0.6352).
- **Time-of-use (TOU / תעו"ז, low voltage), ag/kWh:**

| Season | Months | Peak | Off-peak | Peak hours (Israel time) |
|---|---|---|---|---|
| Summer | Jun–Sep | 172.23 | 50.42 | Sun–Thu 17:00–23:00 (Fri & Sat off-peak all day) |
| Winter | Dec–Feb | 114.70 | 46.63 | Every day 17:00–22:00 |
| Spring/Autumn | Mar–May, Oct–Nov | 49.58 | 45.78 | Sun–Thu 17:00–22:00 (Fri & Sat off-peak all day) |

Holidays count as Saturday and their eves as Friday.

### Fixed charges (bi-monthly low-voltage, incl. 18% VAT)

Set by the Electricity Authority and prorated by the number of days in each billing period. Private suppliers pass these through unchanged; discounts apply only to the per-kWh energy charge.

1. **Distribution:** ₪11.76/mo (flat single-phase), ₪13.64/mo (flat three-phase), or ₪37.88/mo (TOU).
2. **Supply:** ₪18.41/mo (flat single-phase) or ₪18.33/mo (flat three-phase / TOU).
3. **Capacity:** ₪7.29 per kVA per year (₪0.6075/kVA/mo), based on main breaker size (`Amps × 230 V × phases / 1000`):

| Breaker | Capacity | Capacity/mo | Flat total/mo | TOU total/mo |
|---|---|---|---|---|
| 1×25 A | 5.75 kVA | ₪3.49 | ₪33.66 | ₪59.70 |
| 1×40 A | 9.20 kVA | ₪5.59 | ₪35.76 | ₪61.80 |
| 3×25 A | 17.25 kVA | ₪10.48 | ₪42.45 | ₪66.69 |
| 3×40 A | 27.60 kVA | ₪16.77 | ₪48.74 | ₪72.98 |

## English summary

| Supplier | Plan | Discount | When | Notes |
|---|---|---|---|---|
| Bezeq Energy | Fixed | 6% | All hours | |
| Bezeq Energy | Smart day (חוסכים חכם ביום) | 15% | Sun–Thu 07:00–17:00 | Smart meter |
| Bezeq Energy | Smart night (חוסכים חכם בלילה) | 20% | Sun–Thu 23:00–07:00 | Smart meter |
| Super Power (Electra) | Fixed | 6.5% | All hours | |
| Super Power (Electra) | Day (מסלול יום) | 16% | Sun–Thu 07:00–17:00 | Smart meter |
| Super Power (Electra) | Night Plus (לילה פלוס) | 21% | Sun–Thu 23:00–07:00 | Smart meter |
| Cellcom Energy | Fixed | 6% | All hours | |
| Cellcom Energy | Small bill, big discount (חשבון קטן הנחה גדולה) | 5–10% | All hours | By consumption: 10% up to 149 a month (unit not stated) |
| Cellcom Energy | Work from home (עובדים מהבית) | 15% | Sun–Thu 07:00–17:00 | Smart meter |
| Cellcom Energy | Afternoon / evening (צהריים / ערב) | 18% | Sun–Thu 14:00–20:00 | Smart meter |
| Cellcom Energy | Night (מסלול לילה) | 20% | Sun–Thu 23:00–07:00 | Smart meter |
| Amisragaz | Fixed | 7% | All hours | Amisragaz customers only |
| Hot Energy | Fixed | 7% | All hours | Hot Mobile / Next customers only |
| Hot Energy | Fixed | 5% | All hours | All customers |
| Hot Energy | Day saver (חוסכים ביום) | 15% | Sun–Thu 07:00–17:00 | Smart meter |
| Hot Energy | Night saver (חוסכים בלילה) | 20% | Sun–Thu 23:00–07:00 | Smart meter |
| Pazgas | Fixed | 6% | All hours | |
| Pazgas | Accumulation (מסלול צבירה) | 10% as credit | All hours | Credited in the Yellow app, up to ₪50 a month |
| Partner | Fixed | 5% / 6% / 7% | All hours | Year 1 / year 2 / year 3 |
| Partner | Work from home (עובדים מהבית) | 15% | Sun–Thu 07:00–17:00 | Smart meter |
| Partner | Night (מסלול לילה) | 20% | Sun–Thu 23:00–07:00 | Smart meter |

## Original text (Hebrew)

<div dir="rtl">

מצורפת השוואת מחירים בין ספקי החשמל הפרטיים:

**בזק אנרג׳י:**

- 6% קבוע
- תכנית חוסכים חכם ביום: 15% הנחה א-ה 07:00 עד 17:00 (למונה חכם)
- תכנית חוסכים חכם בלילה: 20% הנחה א-ה 23:00 עד 07:00 (למונה חכם)

**סופר פאוור (אלקטרה):**

- 6.5% קבוע
- מסלול יום: 16% הנחה 7:00 עד 17:00 בימים א-ה (למונה חכם)
- לילה פלוס: 21% הנחה 23:00 עד 07:00 בימים א-ה (למונה חכם)

**סלקום אנרג׳י:**

- 6% קבוע
- חשבון קטן הנחה גדולה: 5% - 10% הנחה בהתאם לגודל צריכה (עד 149 בחודש: 10% הנחה)
- עובדים מהבית: 15% הנחה 07:00 עד 17:00 ימים א-ה (למונה חכם)
- צהריים / ערב: 18% הנחה 14:00 עד 20:00 ימים א-ה (למונה חכם)
- מסלול לילה: 20% הנחה 23:00 עד 07:00 ימים א-ה (למונה חכם)

**אמישראגז:**

- 7% קבוע ללקוחות אמישראגז

**הוט אנרג׳י:**

- 7% קבוע ללקוחות הוט מובייל / נקסט
- 5% קבוע לכלל הלקוחות
- חוסכים ביום: 15% הנחה בימים א'-ה' 7:00 עד 17:00 (למונה חכם)
- חוסכים בלילה: 20% הנחה בימים א'-ה' 23:00 ועד 7:00 (למונה חכם)

**פזגז:**

- 6% קבוע
- מסלול צבירה: 10% מחשבון החשמל נצבר באפליקציית Yellow. עד 50 ש״ח בחודש.

**פרטנר:**

- קבוע שנה ראשונה 5%
- שנה שניה 6%
- שנה שלישית 7%
- עובדים מהבית: 15% הנחה 07:00 עד 17:00 ימים א-ה (למונה חכם)
- מסלול לילה: 20% הנחה 23:00 עד 07:00 ימים א-ה (למונה חכם)

</div>
