# Guru99 Bank

**ITI work simulation · Team 2 · Manual testing by Abdallah Hamada**  
[Open in Google Sheets](https://docs.google.com/spreadsheets/d/10HoPNHqzXatN7LMaudNTiB5LEbfR1Oj5tavvbjUrIM8/edit?usp=sharing) · [Download Excel](./Abdallah_Guru99_EditCustomer.xlsx?raw=1) · [View a sample defect](#sample-defect)

I owned test design for **Edit Customer** in a nine-person team at the Information Technology Institute (ITI). I tested whether a manager could update a customer record without losing valid data or saving invalid values. In 50 test cases, clicking **Submit** returned a blank page. I reopened customer records to check what the application had actually saved. In one case, a mobile number containing a letter survived a validation warning and appeared again on lookup.

<img src="./assets/guru99-bank.png" alt="Guru99 Bank demo login page" width="640">

## My role and team documents

- **Requirements clarification.** I raised 12 questions (SIQs) about Edit Customer and contributed to 14 shared questions. For example, I asked whether a manager could edit another manager’s customer. The answer informed my access check in `TC_Edit_Customer_Form_002`.
- **Peer review.** I was the assigned reviewer for 37 test cases covering Delete Customer and Delete Account. The team workbook records feedback on expected results, test data and requirement references.

| Project file | Where to look |
| --- | --- |
| [Phase 1 team test plan](./team/Team_2_Test_Plan.pdf) | Feature ownership and peer review assignments, adapted from the team plan. See Group B. |
| [Team test cases and reviews](./team/Team_2_TestCases_Reviews.xlsx?raw=1) | Open **Testcases** and filter the case ID by `TC_DeleteCustomer_` or `TC_DeleteAccount_`. Column N contains review comments. |
| [Answered SIQs](./team/Team_2_SIQs_Answered.xlsx?raw=1) | Filter **Raised by** for entries containing Abdallah Hamada. |
| [Software requirements](./requirements/Guru99_SRS.pdf) and [mockups](./requirements/Guru99_Mockups.pdf) | Reference documents for the team’s test design. |

The team workbook captures the review stage. The results below come from my [final Edit Customer workbook](./Abdallah_Guru99_EditCustomer.xlsx?raw=1) and cover my feature only.

## Results

| Test cases | Passed | Failed | Blocked | Open defects |
| ---: | ---: | ---: | ---: | ---: |
| 82 | 12 | 69 | 1 | 13 |

After instructor review, I reclassified three Customer ID checks as passed (`Form_002`, `Form_008` and `Form_009`). The recorded alerts correctly blocked access to another manager’s customer, a nonexistent customer and a deleted customer. I used the existing execution evidence. EC-010 now covers eight cases where a format error appeared in the wrong location.

I grouped recurring failures into 13 defect reports and assigned severity and suggested priority separately. I rated five defects High, five Medium and three Low. These are my assessments of the demo application.

| Defect | Cases affected | Finding |
| --- | ---: | --- |
| EC-001 | 50 | Submit returned a blank page, leaving the outcome unclear. |
| EC-002 | 26 | Invalid values remained on the customer record after a validation warning. |
| EC-005 | 2 | City and State accepted 25 letters, but only 20 remained on lookup in an earlier run. |
| EC-012 | 2 | I confirmed that another customer’s email could be saved both exactly and with different capitalization. |
| EC-013 | 1 | Customer ID accepted 10 digits despite a five-digit limit. |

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

## Boundary check · EC-013

In `TC_Edit_Customer_Form_007`, I planned to enter six digits to check whether the field blocked the sixth. During execution I continued typing until the field displayed `1337777777`. The screenshot in **Execution** shows all ten digits before submission. I rated this Low because the evidence establishes an input restriction failure only. It does not establish that the application retrieved a customer with that ID.

## Reading the workbook

Start with **Summary** for the totals or **Bugs** for the findings. To trace a finding, copy a test case ID from the evidence column and search for it in **Execution** or **Cases**.

| Sheet | What it contains |
| --- | --- |
| Summary | Execution totals and status chart |
| Cases | Preconditions, test data, steps, expected results and requirement references |
| Execution | Observed inputs, actual results, verdicts, screenshots and linked bug IDs |
| Bugs | Reproduction steps, impact, severity, suggested priority and representative screenshots |

The `Form` IDs cover the initial customer lookup. The `Page` IDs cover the customer details screen. Screenshots capture individual steps. For checks that required reopening or comparing records, the written results document what I verified manually.
