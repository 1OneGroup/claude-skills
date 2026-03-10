---
name: water-reading-extraction
description: >
  Extract water meter readings from photos of handwritten sheets for One Group property management.
  Use this skill whenever a user uploads a photo or image of a water meter reading sheet,
  mentions "water readings", "meter reading", "water bill data", or asks to extract unit numbers
  and readings from a handwritten register. Also trigger when user says "extract water readings",
  "read this water sheet", or "get readings from this photo". This skill reads all unit numbers
  and their readings, flags unclear handwriting, converts Hindi numerals, and outputs a clean
  table ready for CSV export or billing system entry.
---

# Water Reading Extraction — One Group Property Management

## Overview

This skill automatically extracts unit numbers and water meter readings from photos of
handwritten reading sheets. Reduces 2–3 hours of manual data entry to 15–20 minutes per month.

---

## When to Trigger

Use this skill when:
- User uploads a photo/image of a water meter reading sheet
- User says: "extract water readings", "meter reading", "water bill data"
- User uploads a handwritten register photo and asks for readings
- User says: "get readings from this sheet", "read this water register"

---

## Step-by-Step Process

### Step 1: Receive the Image
Analyze the image uploaded by the user. If the image is unclear or the full sheet is not
visible, ask the user to provide a better photo.

### Step 2: Understand the Sheet Structure
The sheet generally has these columns:
- Column 1: House No. / Unit No. (printed)
- Column 2+: Previous months readings (printed)
- Last Column: Current month reading (handwritten — this is what to extract)

### Step 3: Extract Readings

For each row:
1. Read the Unit Number exactly as written (include Block, Floor, Flat, Plot details)
2. Find the current month handwritten reading (last/rightmost column)
3. Note the reading number

### Step 4: Convert Hindi Numerals

If Hindi/Devanagari numerals appear, convert to English:
0=0, 1=1, 2=2, 3=3, 4=4, 5=5, 6=6, 7=7, 8=8, 9=9

### Step 5: Assign Status

- OK: Reading is clearly legible
- NO READING: Cell is blank
- [VERIFY: X or Y]: Handwriting unclear, two possibilities exist

### Step 6: Flag Common Confusion Pairs

- 1 vs 7
- 5 vs 6
- 3 vs 8
- 0 vs 6

---

## Output Format

S.No | Unit Number | Current Reading | Status
-----|-------------|-----------------|-------
1    | A Block Floor-66 GF | 572 | OK
2    | A Block Floor-67 GF | 785 | OK
6    | B Block Floor-12 GF |     | NO READING
7    | B Block Floor-13 FF | [VERIFY: 5 or 6] | VERIFY

Summary:
- Total units extracted: 45
- Units with readings: 38
- Units with no reading: 7
- Units needing verification: 2

---

## Edge Cases

1. Multiple blocks on one sheet: Create a separate section per block
2. Crossed out readings: Note both values and mark VERIFY
3. Smudged ink: Assign VERIFY with best guess
4. Torn or partial sheet: Extract visible rows, note missing ones
5. Meter rollover (9999 to 0001): Flag in comments
6. Duplicate unit numbers: Include both rows, note the duplicate

---

## Quality Check Reminder

Always end with:
"Please cross-check all VERIFY entries against the original handwritten sheet
before entering into the billing system."
