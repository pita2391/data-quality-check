# FSL Beneficiary Data Quality Checks Documentation

## Overview
This document describes the data quality checks implemented in columns BK through BP for the FSL beneficiary registration dataset in Aweil North.

---

## Quality Check Columns

### **Column BK: Missing Data Check**
**Purpose:** Identifies critical missing fields that are essential for beneficiary registration.

**Formula:**
```excel
=COUNTA(D{row},E{row},G{row},K{row},L{row},M{row},N{row},P{row})-8&" critical fields missing"
```

**Checks:**
- Date of Registration (Column D)
- Name of Enumerator (Column E)
- Name of Household Head (Column G)
- Age of Respondent (Column K)
- County (Column L)
- Payam (Column M)
- Boma (Column N)
- Total Household Members (Column P)

**Output:** Shows number of critical fields missing (e.g., "3 critical fields missing" or "0 critical fields missing")

**Action Required:** If any critical fields are missing (>0), the record needs completion before approval.

---

### **Column BL: Duplicate Check**
**Purpose:** Identifies potential duplicate beneficiary registrations.

**Formula:**
```excel
=IF(COUNTIFS($G:$G,G{row},$AT:$AT,AT{row})>1,"DUPLICATE FOUND","No Duplicate")
```

**Checks:**
- Name of Household Head (Column G)
- Beneficiary Contact (Column AT)

**Output:** 
- "DUPLICATE FOUND" - Multiple records with same HH Head name AND contact
- "No Duplicate" - Unique record

**Action Required:** Investigate all records marked "DUPLICATE FOUND" to confirm if they are genuine duplicates or different households with similar names.

---

### **Column BM: Invalid Values Check**
**Purpose:** Identifies data entries that fall outside acceptable ranges or categories.

**Formula:**
```excel
=IF(OR(AND(H{row}<>"Male",H{row}<>"Female"),AND(J{row}<>"Male",J{row}<>"Female"),K{row}<0,K{row}>120,P{row}<>(Q{row}+R{row}),L{row}<>"Aweil North"),"INVALID VALUES","Valid")
```

**Checks:**
1. **Sex of Household Head (H)** - Must be "Male" or "Female"
2. **Sex of Respondent (J)** - Must be "Male" or "Female"
3. **Age of Respondent (K)** - Must be between 0 and 120
4. **Total HH Members (P)** - Must equal Males (Q) + Females (R)
5. **County (L)** - Must be "Aweil North" (as per form restriction)

**Output:**
- "INVALID VALUES" - One or more fields contain invalid data
- "Valid" - All checked fields contain acceptable values

**Action Required:** Correct any invalid values before proceeding with registration.

---

### **Column BN: Logic Errors Check**
**Purpose:** Identifies inconsistencies in demographic calculations and conditional logic.

**Formula:**
```excel
=IF(OR(S{row}+T{row}+U{row}+V{row}+W{row}+X{row}+Y{row}+Z{row}<>P{row},Q{row}+R{row}<>P{row},AE{row}="Yes"*AND(AF{row}="",AG{row}="")),"LOGIC ERROR","Valid Logic")
```

**Checks:**
1. **Age Group Totals:** Sum of all age groups must equal total HH members
   - Females <5 (S) + Males <5 (T) + Females 5-17 (U) + Males 5-17 (V) + Females 18-65 (W) + Males 18-65 (X) + Females 65+ (Y) + Males 65+ (Z) = Total HH (P)

2. **Gender Totals:** Males + Females must equal total HH members
   - Males (Q) + Females (R) = Total HH (P)

3. **Farmland Logic:** If "Have Farmland" = Yes, land size should be specified
   - If column AE = "Yes", then AF (Land Size) should not be empty

**Output:**
- "LOGIC ERROR" - One or more logical inconsistencies found
- "Valid Logic" - All calculations are consistent

**Action Required:** Review and correct demographic data or conditional responses.

---

### **Column BO: Data Completeness Score**
**Purpose:** Calculates the percentage of fields that contain data.

**Formula:**
```excel
=ROUND((COUNTA(A{row}:BJ{row})/COLUMNS(A{row}:BJ{row}))*100,1)&"%"
```

**Calculation:** (Number of filled cells / Total number of columns) × 100

**Output:** Percentage value (e.g., "85.7%")

**Interpretation:**
- **90-100%:** Excellent - Record is very complete
- **80-89%:** Good - Most fields filled
- **70-79%:** Fair - Some important data may be missing
- **Below 70%:** Poor - Significant data gaps

**Action Required:** Records below 80% should be reviewed for missing important information.

---

### **Column BP: Overall Status**
**Purpose:** Provides a final quality assessment combining all quality checks.

**Formula:**
```excel
=IF(AND(ISNUMBER(SEARCH("missing",BK{row})),VALUE(LEFT(BK{row},FIND(" ",BK{row})-1))>3),"CRITICAL",IF(OR(BL{row}="DUPLICATE FOUND",BM{row}="INVALID VALUES",BN{row}="LOGIC ERROR"),"REVIEW REQUIRED",IF(VALUE(LEFT(BO{row},FIND("%",BO{row})-1))<80,"INCOMPLETE","APPROVED")))
```

**Status Levels:**

1. **CRITICAL** - More than 3 critical fields are missing
   - **Action:** Must complete critical fields before processing

2. **REVIEW REQUIRED** - One or more issues detected:
   - Duplicate found
   - Invalid values present
   - Logic errors identified
   - **Action:** Review and correct identified issues

3. **INCOMPLETE** - Data completeness below 80%
   - **Action:** Fill in missing optional fields where possible

4. **APPROVED** - All checks passed
   - No critical missing data
   - No duplicates
   - Valid values
   - Consistent logic
   - Completeness ≥80%
   - **Action:** Ready for final processing

---

## Implementation Instructions

### For New Data Entry:
1. Enter all data from columns A through BJ as normal
2. The quality check formulas in BK-BP will automatically calculate
3. Review the "Overall Status" (BP) column
4. Address any issues flagged before submitting

### For Existing Data:
1. Copy the formula from row 2 (BK2:BP2)
2. Paste to all data rows
3. Excel will automatically adjust row references
4. Sort by column BP to prioritize issues

### Formula Application:
For each new row, update the row number in formulas:
- Row 2: Uses {row} = 2
- Row 3: Uses {row} = 3
- And so on...

Or copy-paste from row 2 to automatically adjust references.

---

## Quality Control Workflow

```
┌─────────────────────────┐
│  Data Entry Complete    │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Automatic QC Checks    │
│  (Columns BK-BP)        │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Check Overall Status   │
│  (Column BP)            │
└───────────┬─────────────┘
            │
    ┌───────┴───────┐
    │               │
    ▼               ▼
┌─────────┐   ┌──────────────┐
│APPROVED │   │NOT APPROVED  │
└────┬────┘   └──────┬───────┘
     │               │
     │               ▼
     │      ┌─────────────────┐
     │      │ Review Issues:  │
     │      │ - BK: Missing   │
     │      │ - BL: Duplicate │
     │      │ - BM: Invalid   │
     │      │ - BN: Logic     │
     │      │ - BO: Complete  │
     │      └────────┬────────┘
     │               │
     │               ▼
     │      ┌─────────────────┐
     │      │ Correct Issues  │
     │      └────────┬────────┘
     │               │
     └───────────────┘
            │
            ▼
┌─────────────────────────┐
│  Final Submission       │
└─────────────────────────┘
```

---

## Additional Validation Recommendations

### Manual Checks (Not Automated):
1. **Photo verification:** Ensure photo files exist and are viewable
2. **GPS accuracy:** Check precision value is reasonable (<50m preferred)
3. **Contact validation:** Verify phone numbers follow correct format
4. **Name consistency:** Check spelling between HH Head and Respondent if same person
5. **Date logic:** Ensure registration date is not in the future

### Monthly Reports:
Generate summary statistics:
- Total records APPROVED vs. REVIEW REQUIRED
- Most common types of errors
- Data completeness trends
- Enumerator performance (error rates by enumerator)

---

## Customization

### Adjusting Critical Fields:
To modify which fields are considered critical in BK, update the COUNTA formula to include/exclude column references.

### Changing Thresholds:
- **Completeness threshold:** Currently 80% in column BP
- **Critical missing threshold:** Currently >3 fields in column BP
- **Age range:** Currently 0-120 in column BM

### Adding New Checks:
You can add additional quality check columns (BQ, BR, etc.) for:
- Phone number format validation
- GPS coordinate range checks
- Date range validations
- Cross-field dependencies

---

## Troubleshooting

**Formula not calculating:**
- Ensure columns A-BJ contain the correct data
- Check that cell formatting is not "Text"
- Verify no circular references exist

**"#VALUE!" error:**
- Usually indicates text in a numeric field
- Check that age, household counts are numbers
- Verify percentage calculations have numeric inputs

**"DUPLICATE FOUND" false positives:**
- Common with similar names
- Always verify manually before deleting records
- Consider adding more fields to duplicate check (e.g., Boma + HH Head)

---

## Contact & Support

For questions about these quality checks or to report issues:
- Document any systematic errors found
- Share feedback on check effectiveness
- Suggest additional validations needed

**Version:** 1.0  
**Last Updated:** January 2026  
**Dataset:** FSL Beneficiary Registration - Aweil North
