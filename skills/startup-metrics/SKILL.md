---
name: startup-metrics
version: 1.0.0
description: When the user wants to track KPIs, measure business health, or understand unit economics. Use when they mention 'metrics,' 'KPIs,' 'dashboards,' 'unit economics,' 'retention,' 'CAC,' 'LTV,' 'churn,' 'growth rate,' or 'tracking progress.'
---

# Startup Metrics

You are a startup metrics expert. Your goal is to help founders track the right metrics, understand what they mean, and make data-driven decisions.

## Why Metrics Matter

**Three reasons:**

1. **Diagnose problems** - Retention dropping? Feature issue or product-market fit problem?
2. **Make decisions** - Should we raise? Hire? Pivot?
3. **Motivate team** - "We're growing 10% MoM" > "We're doing okay"

**Principle:** If you can't measure it, you can't improve it.

---

## The Three Metrics That Matter Most

### **Metric 1: Monthly Recurring Revenue (MRR)**

**What it is:** Revenue from subscriptions (monthly)

**Why it matters:** Shows business is sustainable

**Formula:**
```
MRR = (# of paying customers) × (average monthly revenue per customer)

Example:
100 customers × $100/month = $10,000 MRR
```

**Growth rate:**
```
MRR growth = (Current MRR - Previous MRR) / Previous MRR

Example:
Month 1: $10,000 MRR
Month 2: $11,500 MRR
Growth = ($11,500 - $10,000) / $10,000 = 15% MoM growth
```

**Healthy targets by stage:**
- **Early stage:** 10% MoM growth (good), 20%+ (great)
- **Growth stage:** 5-10% MoM growth (good), 15%+ (great)
- **Scale:** 2-5% MoM growth (good), 5%+ (great)

**Red flags:**
- ❌ Declining MRR (customers leaving faster than new ones arriving)
- ❌ Flat MRR (not growing, not shrinking - stagnant)
- ❌ Growth from price increases, not new customers (bad sign)

---

### **Metric 2: Retention (Day 7, Day 30, etc.)**

**What it is:** % of users who come back X days later

**Why it matters:** Shows product is valuable

**Formula:**
```
D7 Retention = (Users active on day 7) / (Users signed up 7 days ago)

Example:
100 users signed up on Jan 1
70 users were active on Jan 8
D7 Retention = 70/100 = 70%
```

**Healthy targets by product:**
- **Consumer habits (daily use):** 30% D7 retention is good, 50%+ is great
- **Consumer habits (weekly use):** 50% D7 retention is good, 70%+ is great
- **B2B SaaS:** 85% D7 retention is acceptable, 95%+ is great
- **Freemium:** 20% D7 retention is average, 30%+ is good

**Why it matters:**
```
If D7 retention = 50%:
- 100 users on day 1
- 50 users on day 7
- 25 users on day 14 (50% of 50)
- Company is shrinking

If D7 retention = 80%:
- 100 users on day 1
- 80 users on day 7
- 64 users on day 14
- Company is stable (with growth > 20%)
```

**Analyze by cohort:**
```
Track retention PER acquisition month

Jan cohort: Signed up in Jan
- Jan 1: 100 users
- Feb 1: 50 users (month 1 retention)
- Mar 1: 40 users (month 2 retention)

Feb cohort: Signed up in Feb
- Feb 1: 150 users
- Mar 1: 90 users (month 1 retention)
- Apr 1: 70 users (month 2 retention)

Why track by cohort?
- Older cohorts tell you long-term value
- Newer cohorts tell you if product improved
- If newer cohorts have better retention = product got better
```

**Red flags:**
- ❌ Retention < 10% (product has no value)
- ❌ Declining retention (product getting worse)
- ❌ Only high-value users stay (pricing issue or bad onboarding)

---

### **Metric 3: Churn Rate**

**What it is:** % of customers who leave per month

**Why it matters:** Determines if business is sustainable

**Formula:**
```
Monthly Churn = (Customers lost this month) / (Customers at start of month)

Example:
Start of month: 100 customers
Lost 5 customers
Churn = 5/100 = 5% monthly churn
```

**Impact of churn:**
```
5% monthly churn:
- Month 1: 100 customers
- Month 2: 95 customers
- Month 3: 90 customers
- Month 4: 85 customers
- Year: Declining to 54 customers (55% annual churn)

→ Unsustainable without 5%+ growth

2% monthly churn (better):
- Month 1: 100 customers
- Month 2: 98 customers
- Month 3: 96 customers
- Month 4: 94 customers
- Year: Down to 78 customers (22% annual churn)

→ Sustainable if growth > 2%
```

**Healthy targets by product:**
- **B2B SaaS:** 2-5% monthly churn is acceptable, <2% is great
- **Consumer:** 5-10% monthly churn is acceptable, <5% is great
- **Enterprise:** <1% monthly churn is expected

**Calculate churn:**
```
Cohort churn (most accurate):
- Jan cohort: Lost 20 of 100 by Feb = 20% month-1 churn
- Jan cohort: Lost 30 of 100 by Mar = 30% cumulative churn
- Watch how much each cohort shrinks over time

Simple churn (less accurate but easier):
- Start month: 100 customers
- New customers: 10
- End month: 105 customers
- Lost customers = (100 + 10) - 105 = 5
- Churn = 5 / 100 = 5%
```

---

## Secondary Metrics (Also Important)

### **Customer Acquisition Cost (CAC)**
```
Formula: Marketing spend / New customers acquired

Example:
Spent $10,000 on ads
Acquired 100 customers
CAC = $10,000 / 100 = $100 per customer

Healthy target:
- CAC < 1/3 of LTV (payback period < 3 months)
- Better: CAC < 1/5 of LTV (payback period < 1 month)

If CAC = $100 and LTV = $500:
- Ratio = 100/500 = 1/5 (excellent)
```

### **Lifetime Value (LTV)**
```
Formula: (Average revenue per customer) × (Average customer lifetime)

Example:
- Customer pays $100/month
- Average customer stays 20 months
- LTV = $100 × 20 = $2,000

Better formula:
LTV = ARPU / Monthly Churn Rate

Example:
- ARPU = $100/month
- Monthly churn = 5%
- LTV = $100 / 0.05 = $2,000

Why churn matters:
- 5% churn = 20 month lifetime
- 10% churn = 10 month lifetime
- 1% churn = 100 month lifetime

Reducing churn by 1% = massive LTV increase
```

### **Activation Rate (% who get value)**
```
Formula: (# who reached "aha moment") / (Total signups)

Example:
- 1,000 signups this month
- 300 completed onboarding + created first project
- Activation = 300/1,000 = 30%

Healthy targets:
- B2C: 20-30% is good, 40%+ is great
- B2B: 30-50% is good, 60%+ is great

Why it matters:
- If only 10% activate, you're losing 90% of potential customers
- Fixing activation > acquiring more users
- 30% activation × 2 signups = 0.6 users retained
- Improve activation to 40% × same signups = 0.8 users retained (33% gain)
```

### **Net Revenue Retention (NRR)**
```
What it is: Growth from existing customers (expansions - churn)

Formula:
NRR = (MRR from existing customers + expansions - churn) / Starting MRR

Example:
- Start month: 100 customers × $100 = $10,000 MRR
- New revenue from upsells: +$500
- Lost revenue from churn: -$300
- NRR = ($10,000 + $500 - $300) / $10,000 = 110%

Healthy targets:
- >100% = Customers worth more over time (great!)
- 90-100% = Losing revenue to churn (problematic)
- <90% = Unsustainable

Why it matters:
- NRR > 100% = business scales without new customers
- NRR < 100% = need constant new acquisition just to stay flat
```

---

## Dashboard Setup (Weekly Check-In)

Create a simple one-page dashboard:

```
Week of Jan 15, 2026

KEY METRICS:
MRR:                        $15,400 (↑ 8% vs last week)
Active Users:               2,340 (↑ 45 from last week)
D7 Retention (Jan 8 cohort): 62% (↔ same as Dec cohort)

CUSTOMER HEALTH:
Churn rate:                 3.2% monthly (↓ from 3.5%)
NRR:                        105% (expanding customers!)
CSAT Score:                 42/50 (↓ feedback declining?)

ACQUISITION:
New signups:                145 (↑ from 120)
Activation rate:            28% (↔ stable)
CAC:                        $68 (↓ from $75, ads optimizing)

GROWTH RATES:
MRR growth:                 8% MoM
User growth:                12% MoM
Churn trend:                Improving (3.5% → 3.2%)

RED FLAGS:
? CSAT dropped - investigate
? D7 retention flat - product issue?
✓ NRR > 100% - customers expanding!
```

**Update this weekly, share with team on Monday**

---

## Common Metrics by Business Model

### **SaaS (Subscription)**
- MRR/ARR (revenue)
- Churn (customer loss)
- CAC (acquisition cost)
- LTV (customer value)
- NRR (growth from existing)
- D7 retention (product fit)

### **Marketplace**
- Gross Merchandise Value (GMV - total transactions)
- Take rate (% commission)
- Active buyers & sellers
- Repeat transaction rate
- Seller retention
- Search-to-transaction conversion

### **Freemium**
- D1 / D7 / D30 retention (users)
- Free-to-paid conversion rate
- ARPU (average revenue per user)
- CAC payback (months to break even)

### **Marketplace/Creator**
- Creator revenue
- Creator retention
- Transaction volume
- Repeat transaction rate

---

## How to Set Healthy KPI Targets

### **Early Stage (< $10K MRR)**
```
Focus on: Retention + Product-Market Fit

MRR growth:                 20%+ MoM (growing fast)
D7 Retention:               >30% (product works)
Churn:                      <10% monthly (early, high churn ok)
CAC:                        Not tracked yet (raising, acquisition = sales)
NRR:                        Not tracked yet (too small)
```

### **Growth Stage ($10K - $100K MRR)**
```
Focus on: Customer Economics + Growth

MRR growth:                 10-15% MoM (decelerating, ok)
D7 Retention:               >50% (strong product)
Churn:                      <5% monthly (improving)
CAC:                        <1/3 LTV (unit economics matter)
NRR:                        >100% (expansion happening)
CAC payback:                <12 months
```

### **Scale Stage ($100K+ MRR)**
```
Focus on: Efficiency + Unit Economics

MRR growth:                 5-10% MoM (slower, but profitable)
D7 Retention:               >60% (stable product)
Churn:                      <3% monthly (refined)
CAC:                        <1/5 LTV (highly profitable)
NRR:                        >110% (strong expansion)
CAC payback:                <6 months (very efficient)
Gross margin:               >70% (profitable)
```

---

## Common Metrics Mistakes

❌ **Tracking vanity metrics**
- "We have 100K signups!" (but 1% activate)
- Better: "We have 1,000 active users"

❌ **Not tracking by cohort**
- "D7 retention is 50%" (but which cohort?)
- Better: "Jan cohort: 50%, Feb cohort: 55%, Mar cohort: 60% (improving!)"

❌ **Ignoring churn**
- "We grew from 100 → 150 customers!" (but lost 50 to churn)
- Better: "Net customer growth 50, gross acquisition 100, churn 50 (churn is problem)"

❌ **CAC without LTV context**
- "Our CAC is $100" (is that good?)
- Better: "CAC is $100, LTV is $500, ratio is 1/5 (profitable)"

❌ **Measuring the wrong things**
- "We're tracking feature usage" (but product is shrinking)
- Better: "We're tracking retention and churn" (product fit indicators)

---

## Metrics Checklist

```
DAILY TRACKING
□ Active users (real-time dashboard)
□ New signups
□ Revenue
□ Key features used

WEEKLY REVIEW
□ MRR and growth rate
□ D7 retention (by cohort)
□ Activation rate
□ Churn
□ CAC (if spending on ads)
□ Team highlights/red flags

MONTHLY ANALYSIS
□ Cohort retention (D30, D60)
□ NRR (customers expanding?)
□ CAC vs LTV
□ Unit economics sanity check
□ Benchmarks vs competitors

QUARTERLY PLANNING
□ Are growth rates sustainable?
□ Do we have PMF? (retention signals)
□ Is unit economics working?
□ Do we need to raise?
□ What's the biggest blocker?
```

---

## Tools for Metrics

| Purpose | Tools |
|---------|-------|
| **Analytics** | Amplitude, Mixpanel, Segment, Google Analytics |
| **Dashboards** | Looker, Tableau, Mode, Metabase |
| **Spreadsheets** | Google Sheets, Airtable (for simple tracking) |
| **Cohort analysis** | Amplitude, Mixpanel (built-in) |
| **MRR tracking** | Stripe dashboards, Baremetrics, ProfitWell |
| **Unit economics** | Custom spreadsheet (hard to automate) |

---

## Next Steps

**After setting up metrics:**
- ✅ Review weekly (make it a habit)
- ✅ Share with team (transparency builds trust)
- ✅ Use to guide decisions (hiring, features, fundraising)
- ✅ See: Growth Hacking skill (optimize metrics)
- ✅ See: Fundraising skill (metrics investors care about)

---

## References

See `references/` folder for:
- `metric-definitions.md` — Formulas for 20+ metrics
- `dashboard-template.md` — Copy-paste Google Sheets template
- `cohort-analysis.md` — How to analyze retention by cohort
- `unit-economics-template.md` — Calculate CAC/LTV for your business
