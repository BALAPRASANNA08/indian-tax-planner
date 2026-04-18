# FY27 (2025-26) Indian Tax Planner - Old & New Regime

## Project Overview
Complete tax planning application for FY27 (April 2026 - March 2027) with support for both Old and New Tax Regimes in India. Helps taxpayers choose the best regime and calculate their tax liability.

## Tech Stack
- **Frontend**: Pure HTML5 + CSS3 + JavaScript
- **Database**: Browser Local Storage (client-side only)
- **Styling**: Custom CSS with gradient themes
- **Framework**: None (Single HTML file)

## Key Features Implemented
1. ✅ **Dual Regime Calculation** - Old & New Tax Regime
2. ✅ **Real-time Tax Comparison** - Shows which regime saves more
3. ✅ **Deduction Tracker** - All major Indian deductions (80C, 80D, 80E, HRA, etc.)
4. ✅ **Income Categories** - Salary, business, capital gains, rentals, etc.
5. ✅ **Tax Filing Checklist** - 10 essential documents/items
6. ✅ **Savings Goals** - Track tax liability reserves
7. ✅ **Comprehensive Summary** - Year-end tax planning overview
8. ✅ **Tab Navigation** - Fixed and working tab switching
9. ✅ **FY27 Tax Rules** - Latest 2025-26 Indian tax slabs and rates
10. ✅ **Regime Recommendation** - Automatic advice on best regime choice

## Latest FY27 Tax Rules Implemented

### New Tax Regime
- Basic exemption: ₹4 lakhs
- Standard deduction (salaried): ₹75,000
- Slabs: 0% → 5% → 10% → 15% → 20% → 25% → 30%
- Rebate u/s 87A: Full rebate up to ₹12 lakhs
- Deductions: Limited (no HRA, 80C, 80D)

### Old Tax Regime
- Basic exemption: ₹2.5 lakhs
- Standard deduction (salaried): ₹50,000
- Slabs: 0% → 5% → 20% → 30%
- Rebate u/s 87A: Full rebate up to ₹5 lakhs
- Deductions: Multiple (HRA, 80C, 80D, 80E, Section 24, etc.)

### Common Features
- Health & Education Cess: 4%
- Surcharge: 10% to 37% (based on income)
- Marginal Relief: Applied automatically

## Development Guidelines
- Pure HTML/CSS/JavaScript (no frameworks needed)
- Single file application (`index.html`)
- All calculations done client-side
- Data stored locally in browser
- No external API calls
- Fully responsive design
- Works offline

## File Structure
```
e:\Experiment\
├── index.html (Main application - complete)
├── README.md (Comprehensive user guide)
└── .github/
    └── copilot-instructions.md (This file)
```

## Important Dates (FY27)
- Income Year: 01 April 2026 - 31 March 2027
- ITR Filing Deadline: 31 July 2027
- Belated Filing: Up to 31 Dec 2027 (with penalty)
- Advance Tax Dates: 15-Jun / 15-Sep / 15-Dec / 15-Mar

## Supported Deductions
1. Section 80C: ₹1,50,000 max
2. Section 80D: Medical insurance
3. Section 80E: Student loan interest
4. Section 24: Home loan interest (₹2 lakhs max)
5. HRA: House Rent Allowance

## Browser Support
✅ Chrome/Chromium - Full support
✅ Firefox - Full support
✅ Edge - Full support
✅ Safari - Full support
✅ Mobile browsers - Fully responsive

## How It Works
1. User enters salary + other income
2. Optionally adds deductions (for old regime comparison)
3. Calculator automatically computes both regimes
4. Shows tax in each regime
5. Recommends better regime
6. User can track documents via checklist
7. Set savings goals for tax liability
8. Reviews comprehensive summary

## Future Enhancements (Planned)
- ✅ Separate Tax Breakdown Display (LTCG/STCG/FD Interest separately taxed)
- ✅ Edit/Save per tab with unsaved changes indicator
- ✅ Download as JSON for later re-upload
- Multi-year tracking (FY25, FY26, FY27 comparison)
- What-if scenarios (investment impact calculator)
- Download as PDF report
- Form 16 upload & auto-parse
- Quarterly tax estimation
- Investment recommendations
- Family tax planning
- Tax payment schedule with advance tax calculation
- Deduction reminders & notifications
- ITR form auto-fill guide
- Tax history tracking

## Notes for Development
- All tax calculations are based on latest FY27 rules
- Rebate calculations are automatic
- Cess (4%) is added automatically
- Toggle between regime views works via buttons
- Tab navigation is fixed (all 6 tabs working)
- Real-time calculations update on value changes
