# Guru99 Bank · Edit Customer

**Manual functional testing by Abdallah Hamada**  
[Download the test workbook](./Abdallah_Guru99_EditCustomer.xlsx?raw=1) · [View a sample defect](#sample-defect)

I tested whether a manager could update a customer record without losing valid data or saving invalid values. In 50 test cases, clicking **Submit** returned a blank page. I reopened customer records to check what the application had actually saved. In one case, a mobile number containing a letter survived a validation warning and appeared again on lookup.

<img src="./assets/guru99-bank.png" alt="Guru99 Bank demo login page" width="640">

## Results

| Test cases | Passed | Failed | Blocked | Open defects |
| ---: | ---: | ---: | ---: | ---: |
| 82 | 20 | 61 | 1 | 12 |

I grouped recurring failures into 12 defect reports and assigned severity and suggested priority separately. I rated five defects High, five Medium and two Low. These are my assessments of the demo application.

| Defect | Cases affected | Finding |
| --- | ---: | --- |
| EC-001 | 50 | Submit returned a blank page, leaving the outcome unclear. |
| EC-002 | 24 | Invalid values remained on the customer record after a validation warning. |
| EC-005 | 2 | City and State accepted 25 letters, but only 20 remained on lookup in an earlier run. |
| EC-012 | 2 | I confirmed that another customer’s email could be saved both exactly and with different capitalization. |

A single case can expose multiple defects. For example, `TC_Edit_Customer_Page_037` exposed both the blank response and the saved invalid mobile number. I counted that case once in the execution results and linked it to both defects.

## Test approach

- **Customer lookup** — Checked valid, missing, malformed and nonexistent IDs, along with error placement and Reset behavior.
- **Field validation** — Tested address, city, state, PIN, telephone and email using valid and invalid inputs. I used boundary value analysis for length limits, including 9 versus 10 digits for telephone numbers and 50 versus 51 characters for email.
- **Data persistence** — Compared submitted values with a fresh lookup. I also checked read-only fields, duplicate emails and unsaved changes.
- **Access control** — I marked `TC_Edit_Customer_Form_012` as blocked because I could not verify a customer-role session. The available screenshot showed a manager session.

I used Chrome to test the Guru99 Bank demo and Google Sheets to record steps, expected and actual results, requirement IDs and evidence. The workbook is available in Excel format.

## Sample defect

### EC-011 · Reset leaves a validation error visible

**Status** Open · **Severity** Low · **Suggested priority** Low  
**Test case** `TC_Edit_Customer_Form_013`

1. Sign in as a manager and open **Edit Customer**.
2. Enter `13337A` in **Customer ID**.
3. Move focus out of the field to trigger validation.
4. Click **Reset**.

**Expected** — Reset clears the ID and the validation message.  
**Actual** — Reset clears the ID, but the message “Characters are not allowed” remains visible.

![Empty Customer ID field with the character validation warning still visible after Reset](./assets/reset-validation.png)

## Reading the workbook

Start with **Summary** for the totals or **Bugs** for the findings. To trace a finding, copy a test case ID from the evidence column and search for it in **Execution** or **Cases**.

| Sheet | What it contains |
| --- | --- |
| Summary | Execution totals and status chart |
| Cases | Preconditions, test data, steps, expected results and requirement references |
| Execution | Observed inputs, actual results, verdicts, screenshots and linked bug IDs |
| Bugs | Reproduction steps, impact, severity, suggested priority and representative screenshots |

The `Form` IDs cover the initial customer lookup. The `Page` IDs cover the customer details screen. Screenshots capture individual steps. For checks that required reopening or comparing records, the written results document what I verified manually.
