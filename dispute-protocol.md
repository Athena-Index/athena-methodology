# Dispute Protocol

Trust requires recourse. Athena is designed to be auditable, challengeable, and correctable.

## What may be disputed

Users may dispute:

1. **Claim interpretation**
   - Misclassification of a claim
   - Incorrect timeframe extraction

2. **Evidence errors**
   - Incorrect outcome data
   - Incorrectly recorded source/evidence

3. **Calculation errors**
   - Score math errors
   - Pillar rollups inconsistent with documentation

4. **Methodology concerns**
   - Fairness concerns about a factor
   - Potential bias in scoring

## What may NOT be disputed

Users cannot dispute:

- Methodology design preferences (e.g., "Outcome Alignment should be 40%") 
- Low scores resulting from poor performance
- Public claims made by the entity (e.g., "delete my old predictions")

Principle: Athena documents reality. It does not negotiate reality.

## Process (5 steps)

### Step 1: Submit dispute

Submit a dispute with:
- entity reference
- dispute type
- optional claim reference
- description
- supporting evidence links
- contact email

### Step 2: Initial review (48 hours)

Possible outcomes:
- **Valid**: proceed to investigation
- **Invalid**: falls under "may NOT be disputed"
- **Needs info**: request additional evidence

### Step 3: Investigation (5–10 business days)

Typical checks:
- review extraction/interpretation of the original claim
- verify outcome/evidence
- recompute score manually
- check for systematic errors

Possible findings:
- **Error confirmed**
- **No error**
- **Partial error**

### Step 4: Resolution

If error confirmed:
- correct affected data
- recompute affected score(s)
- publish a resolution note (without doxxing submitters)

If no error:
- provide explanation and walkthrough

### Step 5: Appeal (optional)

- submit within 14 days
- external reviewer assigned
- final decision within 10 business days

## Public logging

Publicly logged:
- dispute ID
- dispute type
- resolution outcome
- resolved date

Not publicly logged:
- submitter identity
- private evidence
- internal deliberations

## Dispute statistics

Athena should publish quarterly:
- total disputes
- dispute types breakdown
- resolution rate
- average resolution time
