JPW Excel Validator - Quick Start
=================================

What you got:
- jpw_excel_validator.py : the validator script
- sample_config.yml      : optional config to map column names, allowed values, etc.

How to run:
1) Install deps (ideally in a virtualenv):
   pip install pandas openpyxl pyyaml

2) Run the validator:
   python jpw_excel_validator.py --input your_weekly_file.xlsx --output validated_output.xlsx

   If your column names/sheet names differ, copy sample_config.yml, edit, and pass:
   python jpw_excel_validator.py --input your_weekly_file.xlsx --output validated_output.xlsx --config my_config.yml

What the output contains:
- Same 5 sheets (names preserved) with a JPW_VALIDATION_STATUS column per row
- Cell-level highlights: RED = ERROR, YELLOW = WARNING
- 'Error Summary' sheet listing every issue with row number & message
- 'README' sheet with a compact explanation of checks

Rules covered (SOP):
1) Avoid Duplicacy (Mobile/User ID per entity). Duplicates flagged as ERROR unless every duplicate row has a valid Action (Addition/Deletion/Updation) -> then WARNING.
2) Enforce proper Partner-Lead mapping: each mapped Lead & Partner must exist in their base sheets.
3) Enforce proper Partner-Merchant mapping: each mapped Merchant & Partner must exist in their base sheets.
4) Validate data formats: disallow placeholder tokens like 'NA', 'N/A', '#', '@' (non-email fields).
5) No spaces in key fields: Phone/Mobile, User ID, Job Role Code.
6) Only allowed 'Action' values: Addition, Deletion, Updation, or blank.
7) Mandatory fields: Name, User ID, Job Role Code, Mobile/Phone, and IDs in mapping. (Email & Action may be blank.)
8) No swapping/misplacement: POA Type should be textual; POA Number should look like an ID. Basic Aadhaar/PAN hints applied.

Tip: Extend sample_config.yml to add your exact column names & any custom POA types unique to JPW.
