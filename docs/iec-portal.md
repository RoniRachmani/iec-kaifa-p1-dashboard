# IEC personal area and TOU calculator

Notes on IEC's web portal (`iec.co.il`), its remote-reading consumption page, period and time-of-use (תעו"ז) calculators, and how its numbers relate to the meter and dashboard.

## Remote-reading consumption (`iec.co.il/consumption-info-menu/remote-reading-info`)

IEC's logged-in remote-reading page displays cumulative smart-meter readings and historical consumption by day, week, or month, and offers a 2-year Excel export under the **לפי תקופה** ("By period") tab.

### API endpoints

All authenticated requests go to `https://iecapi.iec.co.il` with an Okta OAuth2 Bearer JWT (`idToken` from `okta-token-storage` in `localStorage`) plus headers `x-iec-webview: 1` and `x-iec-idt: 1`.

1. **Account and contracts:**
   ```http
   GET https://iecapi.iec.co.il/api/customer
   GET https://iecapi.iec.co.il/api/customer/contract/{bpNumber}
   ```
   Returns contract IDs, `smartMeter`, `isTouz`, `isDomestic`, billing `frequency` (`2` = bi-monthly), and `status` (`1` = active).

2. **Meter metadata:**
   ```http
   GET https://iecapi.iec.co.il/api/DeviceIn/{contractNumber}
   ```
   Also sends a `recaptchtoken` header. Returns `devices[]` with `deviceNumber` (meter serial), `deviceCode` (e.g. `"67"`), `deviceType`, `meterKind`, `isElectronic`, and `connectionSize` (`size`, `phase`, `representativeConnectionSize`, e.g. `1X40`). These fields are used to build `smartMetersList` below. (`GET /api/Device/{contractNumber}` returns a similar summary without `connectionSize` or reCAPTCHA.)

3. **Consumption range (15-minute and daily data):**
   ```http
   POST https://iecapi.iec.co.il/api/Consumption/RemoteReadingRange/{contractNumber}
   ```
   Request body:
   ```json
   {
     "contractNumber": "<contractNumber>",
     "lastInvoiceDate": "YYYY-MM-DD",
     "fromDate": "YYYY-MM-DD",
     "resolution": 1,
     "smartMetersList": [
       { "meterKind": "Consumption", "meterCode": "67", "meterSerial": "<deviceNumber>" }
     ]
   }
   ```
   - `resolution`:
     - `1` (**ביום / Daily**) — 15-minute intervals (`96` per day, kWh to 3 decimal places) plus an hourly `taozList`.
     - `2` (**בשבוע / Weekly**) — daily totals for the week.
     - `3` (**בחודש / Monthly**) — daily totals for the month.
   - Key response fields (under `meterList[0]`):
     - `periodConsumptions[]`: `{ "interval": "<ISO-8601 UTC>", "consumption": <kWh>, "backStream": <kWh>, "status": <int> }`.
     - `futureConsumptionInfo`: `totalImport`, `totalExport`, `futureConsumption` (since `lastInvoiceDate`), `multiplierFactor`, and `currentDate`.
     - `meterStartDate`: earliest date with smart-meter remote readings.
   - Top-level `taozList[]` (populated on `resolution: 1`): hourly `{ "interval": "<ISO-8601 UTC>", "taoz": <int> }` tariff codes. In winter, `taoz: 1` (peak) covers **17:00–22:00 IST Sun–Thu**, and `taoz: 3` (off-peak) covers all other hours including Fri–Sat.

4. **Invoice history (`iec.co.il/invoice-lookup`):**
   ```http
   GET https://iecapi.iec.co.il/api/billingCollection/invoices/{contractNumber}/{bpNumber}
   ```
   Returns several years of bi-monthly invoices with `invoiceId`, `fromDate`, `toDate`, `daysPeriod`, `consumption` (kWh), `readingCode`, `meterReadings[]` (`reading`, `serialNumber`), and `amountOrigin` (₪).

### Caveats for importers and cross-checking

- **Unsorted intervals.** `periodConsumptions` is returned in arbitrary order and must be sorted by `interval` before aggregating or importing.
- **UTC timestamps.** All `interval` values are UTC (`+00:00`), so Israel local midnight is `22:00:00+00:00` (IST, UTC+2) or `21:00:00+00:00` (IDT, UTC+3) of the previous UTC date.
- **Reporting lag.** `RemoteReadingRange` typically lags by 1–2 days, and the most recent date can have a daily total before all 96 15-minute intervals are available. For an up-to-today cumulative kWh total, see `DevicesWithSmartData` under the period calculator below.
- **P1 register match.** `futureConsumptionInfo.totalImport` equals the sum of the meter's P1 import registers (`1-0:1.8.11 + .12 + .13`, i.e. T1 + T2 + T3).
- **Billing basis.** The `/consumption-info-menu` page notes that invoices are generated from billing meter readings rather than ongoing consumption data.
- **Excel export.** Under **לפי תקופה**, IEC provides a button to email an Excel file with up to 2 years of consumption data — a zero-auth alternative to calling the API directly when importing past usage.

## Billing meter readings (`iec.co.il/consumption-info-menu/consumption-and-meters-details`)

Shows the historical meter readings used to issue each invoice, including previous meters replaced during a smart-meter swap.

```http
GET https://iecapi.iec.co.il/api/Device/LastMeterReading/{contractNumber}/{bpNumber}
```

Returns `lastMeters[]`, one object per meter installed on the contract (`serialNumber`, `materialNumber` — e.g. `67` for the Kaifa MA110M, `registerNumber`), each with `meterReadings[]`:
- `reading` (integer cumulative kWh at billing read)
- `readingDate` (`YYYY-MM-DDT00:00:00`)
- `usage` (billed kWh for that period)
- `readingCode`: `"01"` = field reading (קריאה בשטח), `"11"` = initial/estimated reading, `"25"` = smart-meter remote reading (קריאה מרחוק).

## Current-period bill calculator (`iec.co.il/calculators/period`)

Estimates the full bill (consumption + fixed distribution + fixed supply + capacity charge + VAT) since the last invoice, under the flat residential tariff. Unlike the TOU calculator, all math runs **client-side** in the browser using two endpoints that are directly useful to the dashboard:

1. **Live IEC flat-rate tariff table (CMS-cached JSON):**
   ```http
   GET https://iecapi.iec.co.il/api/content/he-IL/calculators/period
   ```
   Returns `period_Calculator_Rates` (all prices ex-VAT, plus `vat` and `lastUpdated`):
   ```json
   {
     "homeRate": 0.5383,
     "generalRate": 0.5383,
     "divisionPaymentSinglePhase": 9.97,
     "divisionPaymentThreePhase": 11.56,
     "supplyPaymentSinglePhase": 15.6,
     "supplyPaymentThreePhase": 15.53,
     "kvaRate": 6.18,
     "connectionToPowerSize": {
       "1X25": 5.75, "1X40": 9.2,
       "3X25": 17.32, "3X40": 27.71, "3X63": 43.65, "3X80": 55.43
     },
     "vat": 18.0,
     "lastUpdated": "2026-07-01T00:00:00Z"
   }
   ```
   Multiplying by `1 + vat/100` (`1.18`) reproduces the July 2026 tariff sheet in [`meter.md`](meter.md#8-iec-tariffs-from-1-july-2026-incl-18-vat) §8 (`0.6352 ₪/kWh`, `₪11.76` + `₪18.41` = `₪30.17/mo` single-phase fixed, `₪7.29/kVA/yr`). The calculator prorates monthly fixed charges and the annual capacity charge (`kvaRate × kVA × days / 365`) across the elapsed billing days.

2. **Fresher smart-meter cumulative reading (0-day lag):**
   ```http
   GET https://iecapi.iec.co.il/api/Device/DevicesWithSmartData/{contractNumber}/{deviceNumber}
   ```
   Returns `counterDevices[0]` with:
   - `lastBilling` (cumulative kWh to 0.1 kWh) and `lastBillingDate` — updated to the current day, ahead of `RemoteReadingRange`'s 1–2 day lag.
   - `lastMR` and `lastMRDate` — last billed meter reading and date, with `lastMRTypeDesc` (e.g. `"קריאה אמיתית מרחוק מניה חכמה"`).
   - `connectionSize` (`size`, `phase`, `representativeConnectionSize`) and `deviceDigitLength` (`6`).

## TOU calculator (`iec.co.il/calculators/touz`)

IEC's logged-in TOU calculator compares what a past bi-monthly invoice would have cost under the **TOU (תעו"ז)** tariff versus the **flat (אחיד)** tariff.

### How the calculation works

All energy and tariff math runs **server-side** on IEC's backend; the browser receives only rounded shekel totals and does not see interval kWh readings, tariff rates, season boundaries, or holiday rules.

1. **Eligibility & invoice list:**
   ```http
   GET https://iecapi.iec.co.il/api/calculator/touz/{contractNumber}/{bpNumber}/compatible
   ```
   Returns `isCompatible` and `availableInvoiceDates[]`, each with `invoiceNumber`, `fullDate`, `fromDate`, and `toDate`.

2. **Calculation per invoice:**
   ```http
   POST https://iecapi.iec.co.il/api/calculator/touz/{contractNumber}
   ```
   - On initial load, the body is empty and the backend defaults to the latest invoice.
   - Selecting another period sends `{ "invoiceNumber": ..., "fromDate": ..., "toDate": ... }`.
   - Response fields:
     - `status`: `0` Success, `1` GeneralError, `2` ReplacedDeviceError (e.g. meter swap during the billing period), `3` TemporaryError.
     - `peakAmount`: TOU peak-hours cost (₪, rounded).
     - `lowAmount`: TOU off-peak cost (₪, rounded).
     - `touzRateAmount`: Total TOU consumption cost (₪, rounded).
     - `flatRateAmount`: Total flat-rate consumption cost (₪, rounded).
     - `invoiceNumber`: Invoice calculated.
     - `fromDate`: Earliest date with usable smart-meter interval data; the UI filters the invoice dropdown to `max(2023-01-01, fromDate)`.

The only calculation done in the browser is `Math.abs(touzRateAmount - flatRateAmount)` for the summary line.

### Caveats when interpreting the results

- **Fixed charges are excluded.** The page disclaimer states that the calculator covers consumption only and omits fixed charges, credits, and other invoice line items. For a bi-monthly low-voltage residential customer (July 2026 tariff sheet — see [`meter.md`](meter.md#8-iec-tariffs-from-1-july-2026-incl-18-vat) §8), the TOU fixed charge is **₪26/month higher** than flat (₪56.21 vs ₪30.17/month, or about **₪52 per bi-monthly bill**). Any TOU "savings" shown by the calculator must exceed ~₪52 per bi-monthly bill just to break even.
- **Independent rounding.** `peakAmount`, `lowAmount`, and `touzRateAmount` are each rounded independently to whole shekels, so `peakAmount + lowAmount` can differ from `touzRateAmount` by ±1 ₪.

### Using it to validate local calculations

Because the calculator reports consumption-only totals over exact `fromDate`–`toDate` billing periods, it can be used as a ground-truth check when implementing or verifying local TOU/flat calculations (e.g. from IEC's 15-minute usage export or full-cycle P1 logs):

- Check `peakAmount`, `lowAmount`, and `flatRateAmount` against local sums over the same `fromDate`–`toDate` window (expect up to ±1 ₪ difference from IEC's rounding).
- Useful for verifying season transitions, holiday handling, DST boundaries, and the meter's T1/T3 register split.
