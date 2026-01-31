# SwiftTranslator (IT23733008)

This project is a Singlish to Sinhala real-time translator functionality, accompanied by an automated test suite driven by Excel data.

## Project Structure

- **scripts/**: Contains utility scripts.
  - `update_test_data.js`: Parses `IT23733008_EXCEL.xlsx` and updates `test-data/test-cases.json`.
- **test-data/**: Contains the test data source.
  - `IT23733008_EXCEL.xlsx`: The source Excel sheet with test cases.
  - `test-cases.json`: Generated JSON file used by the test suite.
- **tests/**: Contains Playwright test specs.
  - `excel-functional.spec.js`: Main functional test suite.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Install Playwright browsers:
   ```bash
   npx playwright install
   ```

## Workflow

### 1. Update Test Data
If you modify the Excel sheet (`IT23733008_EXCEL.xlsx`), run the following script to regenerate the JSON test data:

```bash
node scripts/update_test_data.js
```

### 2. Run Tests
Execute the functional tests using Playwright:

```bash
npx playwright test tests/excel-functional.spec.js
```

To run in UI mode:
```bash
npx playwright test tests/excel-functional.spec.js --ui
```

## IT Number
This project is associated with IT Number: **IT23733008**
