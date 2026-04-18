# FY27 Tax Planner - Enhancement Plan

## 📊 1. SEPARATE TAX TREATMENT DISPLAY (Most Important)

### Problem
Currently, income is combined and taxed together. But in reality:
- **FD Interest** → Taxed at slab rates (20% for higher income)
- **STCG** → Added to income taxed at slab rates
- **Dividend (Domestic)** → Included in income + 37% surcharge might apply
- **LTCG (Shares/MF)** → 20% flat rate (separate calculation)
- **LTCG (Property)** → 20% with indexation benefit
- **LTCG (Other)** → 20% with indexation benefit
- **Rental Income** → Taxed at slab rates after deductions

### Solution - Tax Breakdown Section
Add a new section in **Calculator Tab** showing:

```
INCOME TAX CALCULATION BREAKDOWN
═══════════════════════════════════════════════════════════

INCOME COMPONENT     AMOUNT        TAX RATE      TAX DUE
────────────────────────────────────────────────────────
Salary Income        ₹50,00,000    Slab (30%)    ₹15,00,000
FD Interest           ₹1,00,000    Slab (30%)    ₹30,000
Dividend Income       ₹50,000       Slab (30%)    ₹15,000
STCG                 ₹2,00,000     Slab (30%)    ₹60,000
────────────────────────────────────────────────────────
Taxable @ Slab Rates  ₹53,50,000                  ₹15,05,000

LTCG (Shares) - 20% flat    ₹5,00,000    20%       ₹1,00,000
  Less: ₹1L exemption       (₹1,00,000)
  Net Taxable LTCG          ₹4,00,000
  Tax @ 20%                                        ₹80,000

Rental Income (after exp)   ₹50,000      Slab      ₹15,000
════════════════════════════════════════════════════════════
TOTAL TAX BEFORE CESS                              ₹16,00,000
Health & Education Cess (4%)                       ₹64,000
────────────────────────────────────────────────────────
TOTAL TAX LIABILITY                               ₹16,64,000
```

### Implementation
- Create a **"Tax Breakdown"** card in Calculator tab
- Show each income component separately
- Display its tax rate and tax amount
- Explain WHY it's taxed that way
- Update real-time as user enters values

---

## 💾 2. DATA PERSISTENCE & EDIT/SAVE FUNCTIONALITY

### Current Issue
- Data might be lost if user navigates away
- No indication of unsaved changes
- Can't easily see what was changed

### Solution - Per-Tab Save System

**Features:**
1. **Save Button** on each tab (Calculator, Deductions, Income, etc.)
2. **Unsaved Changes Indicator** - Red dot on tab if changes detected
3. **Last Saved Timestamp** - Shows "Last saved: 2 min ago"
4. **Discard Changes** - Option to discard unsaved changes
5. **Auto-Save Warning** - "You have unsaved changes" before leaving

**Visual Example:**
```
┌─ Deductions Tab 🔴 (red dot = unsaved)
├─ Last saved: 5 minutes ago
├─ [✏️ EDIT] [💾 SAVE] [↩️ DISCARD CHANGES]
└─ Status: 3 fields changed
```

### Implementation Steps
- Track original vs current values for each input
- Add save handlers to localStorage
- Show change indicators
- Add confirmation dialogs

---

## 📥 3. DOWNLOAD & UPLOAD DATA

### Download Format Options

#### Option A: JSON (Best for Re-uploading)
```json
{
  "exportDate": "2026-04-18",
  "fiscalYear": "2026-27",
  "userData": {
    "salary": 5000000,
    "otherIncome": 200000,
    "deductions": { ... }
  },
  "calculations": {
    "newRegimeTax": 1664000,
    "oldRegimeTax": 1500000
  }
}
```

#### Option B: PDF Report (For printing/sharing)
- Professional tax summary
- All deductions detailed
- Regime comparison
- Recommendation
- Important dates & contacts

#### Option C: CSV (For spreadsheet analysis)
- Easy import to Excel
- Compare multiple years
- Track over time

#### Option D: Excel Sheet (Most user-friendly)
- Multiple sheets: Summary, Deductions, Income, Breakdown, Comparison
- Pre-formatted cells
- Auto-calculated formulas

### Upload/Import
- Drag-drop JSON file to restore previous calculation
- Merge with existing or replace
- Version history (keep last 5 calculations)

---

## 💡 4. OTHER SUGGESTED FEATURES

### A. Multi-Year Tracking
- Calculate taxes for FY25, FY26, FY27 side-by-side
- See how tax changes year-over-year
- Track career growth impact on tax

### B. What-If Scenarios  
- "What if I invest ₹1L more in 80C?" → See new tax instantly
- "What if I get ₹50K bonus?" → Impact analysis
- "When should I opt for New Regime?" → Income threshold calculator

### C. Tax Payment Schedule
- Quarterly advance tax calculation
- Reminder dates (15-Jun, 15-Sep, 15-Dec, 15-Mar)
- Suggested payment amounts

### D. Form 16 Upload & Auto-Fill
- Upload employer Form 16
- Auto-parse salary, TDS, investments
- Reduce manual entry errors

### E. Investment Recommendations
- "To reduce tax, invest ₹X in PPF"
- Smart investment suggestions
- Best allocation across 80C options

### F. Quarterly Estimation
- Predict yearly tax
- Check if advance tax needed
- Payment schedule

### G. Family Tax Planning
- Combine spouse income
- Split income scenarios
- Family deduction optimization

### H. Tax History & Tracking
- Save calculations over time
- Compare years
- See tax trend

### I. Deduction Reminders
- "80C investment deadline approaching"
- "FD maturity - reinvest for new 80C"
- "Health insurance renewal due"

### J. ITR Checklist with Links
- Download links to forms
- Step-by-step ITR filing guide
- Common mistakes to avoid

---

## 🎯 PRIORITY RANKING

**High Priority (Implement First)**
1. ✅ Separate Tax Treatment Display (LTCG/STCG/FD breakdown)
2. ✅ Edit/Save per tab with unsaved indicator
3. ✅ Download as JSON (for later upload)

**Medium Priority**
4. Multi-year tracking
5. What-if scenarios
6. Download as PDF

**Nice to Have**
7. Form 16 upload
8. Investment recommendations
9. Family tax planning

---

## 📋 IMPLEMENTATION CHECKLIST

- [ ] Add **Tax Breakdown** section to Calculator tab
  - [ ] Component | Amount | Rate | Tax Due format
  - [ ] Separate LTCG calculation explanation
  - [ ] Real-time updates
  
- [ ] Add **Edit/Save System**
  - [ ] Save button per tab
  - [ ] Unsaved changes tracker
  - [ ] Timestamp display
  - [ ] Discard option
  
- [ ] Add **Download/Upload**
  - [ ] Download as JSON button
  - [ ] Download as PDF button
  - [ ] Upload/Import JSON feature
  - [ ] Version history (last 5)

- [ ] Add **Multi-Year Tracking**
  - [ ] Select fiscal year dropdown
  - [ ] Side-by-side comparison

- [ ] Add **What-If Scenarios**
  - [ ] Scenario builder
  - [ ] Impact calculator
  - [ ] Save scenarios
