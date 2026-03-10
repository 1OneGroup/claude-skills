---
name: GST Reconciliation
description: >
  Complete GSTR-2B reconciliation engine for Indian GST compliance across multi-company portfolios.
  Use this skill whenever the user uploads a GST reconciliation file and says anything like "reconcile",
  "run reco", "run GST reco", "check ITC", "match 2B", "process this month's data", or uploads an Excel
  file containing a "2B" sheet and/or a "Books" sheet. Also trigger when the user asks about ITC at risk,
  Not in Books, Not in 2B, self-reversing entries, or month-wise ITC comparison. This skill must be read
  BEFORE writing any reconciliation code — it contains critical matching logic, data quality fixes, and
  entity mappings that cannot be reconstructed from first principles. Execute the full pipeline end-to-end
  with no clarifying questions.
---

# 💰 GST Reconciliation Skill

## Purpose
Reconcile GSTR-2B portal data against company Books to identify mismatches and quantify ITC (Input Tax Credit) at risk. When user uploads a file and says "reconcile" (or similar), execute the **full pipeline** end-to-end and produce a formatted multi-sheet Excel output — **no clarifying questions needed**.

---

## STEP 0 — ALWAYS READ FIRST

```
view /mnt/skills/public/xlsx/SKILL.md
```
Read the xlsx skill before writing any openpyxl code. It contains critical patterns for reliable Excel generation.

---

## CRITICAL LESSONS LEARNED

| Issue | Root Cause | Fix |
|-------|-----------|-----|
| Puma 150+ records with `'-'` Invoice Values | ERP export only populates CGST/SGST, not Invoice/Taxable Value | **Never reconstruct values.** Match via K2b/K3b/K3c (Total Tax keys) |
| OPR "MAKE MY TRIP" false NIB | Party name entered as invoice number | Detect `BAD_INV_KEYWORDS`; skip K1, fall through to value keys |
| False "Not in 2B" entries | Self-reversing invoice+credit note pairs on Books side | Bilateral self-reversing detection (both 2B and Books sides) |
| SOB/SPICE entity split | SPICE in Books = SOB in 2B | Company map: `SPICE → SOB` |
| OCI Delhi ~50% match rate | Structural gap: more 2B records than Books — supplier filed, company hasn't booked | Expected — not algorithm failure |
| Near-total match failure | Case mismatch: `"puma"` vs `"Puma"` | Case-insensitive company name standardization |
| Value parse errors | `"11728..50"`, `"16590 Cr"`, `"-"` | `clean_value()` handles all edge cases |
| Stale header rows in Books | `"GSTIN of supplier"` repeated as a data row | Filter rows where GSTIN equals the column header string |
| Prior-period Puma records | Separate Sheet1 with additional Books entries | Auto-detect and append Sheet1/Sheet2 if they contain GSTIN data |

---

## 1. DATA LOADING

### 1.1 Load 2B Sheet — Hidden Columns Are Critical

```python
df_2b = pd.read_excel(file, sheet_name='2B')
df_2b = df_2b.rename(columns={
    'Unnamed: 15': 'Matched_Flag',
    'Unnamed: 16': 'Company',       # ← company-wise filtering key
    'Unnamed: 17': 'Match_Count',
    'Unnamed: 18': 'Invoice_Source',
})
```

### 1.2 Load Books Sheet

```python
df_books = pd.read_excel(file, sheet_name='Books')
df_books = df_books[df_books['GSTIN of supplier'] != 'GSTIN of supplier'].copy()
```

### 1.3 Auto-Detect & Append Extra Sheets

```python
for sheet_name in ['Sheet1', 'Sheet2']:
    try:
        df_extra = pd.read_excel(file, sheet_name=sheet_name, header=None)
        if df_extra[0].astype(str).str.match(r'\d{2}[A-Z]{5}\d{4}[A-Z]\d[A-Z\d]{2}').any():
            df_extra.columns = ['GSTIN of supplier','Trade/Legal name','Invoice number',
                                'Invoice type','Books Date','Invoice Date',
                                'Invoice Value(₹)','Taxable Value (₹)','IGST','CGST','SGST','Company']
            for c in df_books.columns:
                if c not in df_extra.columns: df_extra[c] = np.nan
            df_books = pd.concat([df_books, df_extra[df_books.columns]], ignore_index=True)
    except: pass
```

---

## 2. DATA CLEANING

### 2.1 Value Cleaning

```python
def clean_value(v):
    if pd.isna(v): return np.nan
    if isinstance(v, (int, float)): return float(v)
    s = str(v).strip()
    if s == '-': return np.nan
    if s.upper().endswith('CR'): return -float(s.upper().replace('CR','').strip())
    if s.upper().endswith('DR'): return float(s.upper().replace('DR','').strip())
    s = re.sub(r'\.{2,}', '.', s)
    try: return float(s)
    except: return np.nan
```

**⚠️ Do NOT reconstruct missing Invoice/Taxable Values from tax components.** Records with `'-'` or NaN values are matched via Total Tax keys (K2b, K3b, K3c).

### 2.2 Company Name Standardization

```python
company_map = {
    'OPR':'OPR','opr':'OPR',
    'Puma':'Puma','puma':'Puma','PUMA':'Puma',
    'SOB':'SOB','sob':'SOB','SPICE':'SOB',   # SPICE = SOB ← critical
    'Phoenix':'Phoenix','phoenix':'Phoenix',
    'OCI Haryana':'OCI Haryana','OCI haryana':'OCI Haryana',
    'OCI Mohali':'OCI Mohali','OCI mohali':'OCI Mohali',
    'OCI Delhi':'OCI Delhi','OCI delhi':'OCI Delhi',
    'OCI Bhiwadi':'OCI Bhiwadi','OCI bhiwadi':'OCI Bhiwadi',
    'OHC':'OHC','ohc':'OHC',
    'SJS':'SJS','sjs':'SJS',
    'SSL':'SSL','ssl':'SSL',
    'Unnati':'Unnati','unnati':'Unnati',
}
```

If new company names appear that aren't in the map, preserve them as-is and flag in the output summary.

---

## 3. MATCHING ENGINE — 15-KEY SEQUENCE

Apply keys in strict priority order. Once matched, a record cannot re-match (one-to-one).

| Priority | Key | Tolerance | Purpose |
|----------|-----|-----------|---------|
| K1 | GSTIN + Invoice Number | Exact | Best match — skip bad invoices |
| K2 | GSTIN + Date + Taxable Value | ±₹1 | Standard date+value |
| **K2b** | GSTIN + Date + Total Tax | ±₹1 | **`'-'` record fallback** |
| K3 | GSTIN + Taxable Value | ±₹1 | Value match, date differs |
| **K3b** | GSTIN + Total Tax | ±₹1 | **Tax-only for missing values** |
| **K3c** | GSTIN + CGST + SGST | ±₹1 each | **Component-level intra-state** |
| K4 | GSTIN + Invoice Value | ±₹1 | |
| K5 | GSTIN + ABS(Invoice Value) | ±₹1 | Credit notes (sign reversal) |
| K6 | GSTIN + Invoice Value | ±₹50 | Rounding tolerance |
| K6b | GSTIN + Total Tax | ±₹50 | Tax rounding |
| K7 | GSTIN + ABS(Invoice Value) | ±₹50 | Credit notes with tolerance |
| K8 | GSTIN + Invoice Value | ±5% (>₹5000) | Large invoice % tolerance |
| K8b | GSTIN + Total Tax | ±5% (>₹100) | Large tax % tolerance |
| K9 | Aggregate Total Tax | ±₹5 | Split invoices (multi-Books = 1 x 2B) |
| K10 | Self-Reversing Detection | Net ≈ 0 | Exclude netting pairs — BOTH sides |

### 3.1 Helper Functions

```python
def normalize_inv(inv):
    if pd.isna(inv): return ''
    return re.sub(r'[^A-Z0-9]', '', str(inv).strip().upper())

BAD_INV_KEYWORDS = ['PVT', 'LTD', 'LIMITED', 'PRIVATE']
def is_bad_invoice(inv):
    if pd.isna(inv): return False
    s = str(inv).upper()
    return any(kw in s for kw in BAD_INV_KEYWORDS) and len(s) > 20
```

### 3.2 One-to-One Matching Loop

```python
def m(match_func, key_name):
    for idx1 in c_2b[~c_2b['matched']].index:
        row1 = c_2b.loc[idx1]
        for idx2 in c_books[~c_books['matched']].index:
            row2 = c_books.loc[idx2]
            if match_func(row1, row2):
                c_2b.loc[idx1, ['matched','match_key']] = True, key_name
                c_books.loc[idx2, ['matched','match_key']] = True, key_name
                break
```

### 3.3 K9 — Split Invoice Aggregate Matching

```python
# Run after all 1:1 keys
for gcols in [['gstin','inv_date'], ['gstin']]:
    for key, grp in c_books[~c_books['matched']].groupby(gcols):
        if len(grp) < 2: continue
        agg = grp['total_tax'].sum()
        if pd.isna(agg) or agg == 0: continue
        g = key[0] if isinstance(key, tuple) else key
        for i1 in c_2b[~c_2b['matched']].index:
            if c_2b.loc[i1,'gstin']==g and abs(c_2b.loc[i1,'total_tax']-agg)<=5:
                c_2b.loc[i1,['matched','match_key']] = True,'K9'
                for i2 in grp.index: c_books.loc[i2,['matched','match_key']] = True,'K9'
                break
```

### 3.4 K10 — Self-Reversing Detection (BILATERAL — BOTH SIDES)

**Apply to BOTH the 2B side (NIB) and the Books side (NI2B).** Suppliers issuing invoice+credit note pairs that net to zero should be excluded from mismatch counts on whichever side they appear.

```python
def detect_self_reversing(df):
    excluded = set()
    for gstin in df['gstin'].unique():
        sub = df[(df['gstin']==gstin) & (~df.index.isin(excluded))]
        if len(sub) < 2: continue
        vs = sub['inv_val'].sum() if sub['inv_val'].notna().all() else None
        ts = sub['total_tax'].sum()
        # Mode 1: Whole GSTIN nets to zero
        if (vs is not None and abs(vs)<10) and abs(ts)<10:
            excluded.update(sub.index); continue
        # Mode 2: Pairwise cancellation
        pos = sub[sub['inv_val']>0]; neg = sub[sub['inv_val']<0]
        pm, nm = set(), set()
        for pi,pr in pos.iterrows():
            if pi in pm: continue
            for ni,nr in neg.iterrows():
                if ni in nm: continue
                if abs(pr['inv_val']+nr['inv_val'])<1 and abs(pr['total_tax']+nr['total_tax'])<1:
                    pm.add(pi); nm.add(ni); break
        excluded.update(pm); excluded.update(nm)
    return excluded

# Apply to 2B side (Not in Books)
for idx in detect_self_reversing(c_2b[~c_2b['matched']]):
    c_2b.loc[idx,['matched','match_key']] = True,'SelfRev-2B'

# Apply to Books side (Not in 2B)
for idx in detect_self_reversing(c_books[~c_books['matched']]):
    c_books.loc[idx,['matched','match_key']] = True,'SelfRev-Books'
```

**Known self-reversing examples:**
- Puma: Arete Design Studio — 3 invoices + 3 credit notes (₹8.85L each)
- Puma: Quality Enterprises — 1 invoice + 1 credit note (₹2,630)
- OHC: Gwalec Electricals — 1 invoice + 1 credit note (₹60,525)
- Phoenix: Schindler, ICS — pairwise cancellations

---

## 4. OUTPUT STRUCTURE

### 4.1 Summary Sheet

Columns: `Company | 2B Records | Books Records | Matched | Match Rate | Not in Books | Not in 2B | ITC at Risk (IGST) | ITC at Risk (CGST) | ITC at Risk (SGST) | Total ITC at Risk`

Include a **TOTAL row** at the bottom.

### 4.2 Per-Company Detail Sheets

**Not in Books section** — Orange header (`fgColor='FFA500'`):
- GSTIN, Trade Name, Invoice#, Type, Date, Invoice Value, Taxable Value, IGST, CGST, SGST, Cess, Filing Period

**Not in 2B section** — Dark green header (`fgColor='548235'`):
- GSTIN, Trade Name, Invoice#, Type, Books Date, Invoice Date, Invoice Value, Taxable Value, IGST, CGST, SGST
- Section header shows record count + total ITC at risk

### 4.3 ITC Reconciliation Table (per company, below NIB/NI2B)

Blue header (`fgColor='4472C4'`):

| Particulars | IGST | CGST | SGST | Total |
|-------------|------|------|------|-------|
| Total As Per Books | sum Books IGST | sum Books CGST | sum Books SGST | sum |
| Add: Not in Books | NIB IGST | NIB CGST | NIB SGST | sum |
| Less: Not in 2B | NI2B IGST | NI2B CGST | NI2B SGST | sum |
| _(blank row)_ | | | | |
| Total as per 2B | Books+NIB-NI2B | ... | ... | sum |
| _(blank row)_ | | | | |
| Input to be Claimed | = Total as per 2B | ... | ... | sum |

### 4.4 Month-wise ITC Comparison (per company, below Reco Table)

Dark teal header (`fgColor='2F5496'`). Financial year months April → March.

Columns: `Particulars | 3B Claimed IGST | 3B Claimed CGST | 3B Claimed SGST | 2B Drafted IGST | 2B Drafted CGST | 2B Drafted SGST`

- **3B Claimed** = Books records grouped by invoice month
- **2B Drafted** = 2B records grouped by invoice date month (**not** filing period)
- Include a **Total row** at the bottom

```python
FY_MONTHS = ['April','May','June','July','Aug','Sept','Oct','Nov','Dec','Jan','Feb','Mar']
MONTH_MAP = {4:'April',5:'May',6:'June',7:'July',8:'Aug',9:'Sept',
             10:'Oct',11:'Nov',12:'Dec',1:'Jan',2:'Feb',3:'Mar'}
```

### 4.5 General Formatting

- Font: Arial throughout, size 10 for data
- Headers: Bold, white text on colored background
- Currency columns: `#,##0.00`
- Match Rate: `0.0%`
- Column widths: GSTIN=18, Trade Name=25, Invoice#=22, Values=14
- Thin borders on all cells

---

## 5. EXPECTED MATCH RATES (reference)

| Company | Typical Range | Notes |
|---------|--------------|-------|
| SOB | 93–95% | Stable |
| OCI Haryana | 92–93% | Large dataset |
| Puma | 88–92% | Depends on `'-'` handling |
| OCI Mohali | 90–91% | |
| OPR | 88–90% | Watch bad invoice# |
| Phoenix | 86–88% | |
| OCI Bhiwadi | 85–89% | Small dataset |
| OCI Delhi | 50–60% | **Structural gap — expected** |
| OHC | 65–70% | Small, high variance |
| SJS | 35–40% | Very small, many NIB |

**Red flags:** Match rate <70% for >50 records · ITC at Risk >₹5L for any single company · GSTIN fully absent from 2B (supplier not yet filed — re-download 2B after filing deadline)

---

## 6. DEFINITIONS

| Term | Meaning |
|------|---------|
| **NIB (Not in Books)** | In 2B but missing from Books — verify and book if valid |
| **NI2B (Not in 2B)** | In Books but supplier hasn't filed — **ITC at risk** |
| **ITC at Risk** | Tax claimed in Books but not yet claimable (missing from 2B) |
| **Self-Reversing** | +X and -X entries for same GSTIN netting to zero — no ITC impact |
| **Split Invoice** | Multiple Books records summing to one 2B record |
| **3B Claimed** | Month-wise tax from Books (what was filed in GSTR-3B) |
| **2B Drafted** | Month-wise tax from 2B portal (what suppliers reported) |

---

## 7. EXECUTION CHECKLIST

When user uploads file and says "reconcile":

- [ ] Read `/mnt/skills/public/xlsx/SKILL.md`
- [ ] Load 2B, Books, and any extra sheets (Sheet1/Sheet2)
- [ ] Clean values, filter header rows, standardize company names
- [ ] Run 15-key reconciliation per company
- [ ] Generate Excel: Summary + per-company sheets (NIB, NI2B, ITC Reco Table, Month-wise)
- [ ] Print console stats showing per-company match rates + totals
- [ ] Present output file
- [ ] Provide brief summary: overall match rate, ITC at risk, data quality flags, companies needing follow-up

**Do NOT ask clarifying questions — run the full pipeline immediately.**

---

## 8. KNOWN LIMITATIONS

1. Records without GSTIN cannot be auto-matched (flag for manual review)
2. Value gaps >5% and >₹50 won't match — require manual investigation
3. OCI Delhi structural gap is expected — not a failure
4. 2B downloaded before supplier filing deadline will show timing gaps — re-download after deadline
5. Prior period adjustments and partial advances require manual review
