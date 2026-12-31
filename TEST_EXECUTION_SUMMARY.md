# Test Execution Summary – CityLights Accessibility Testing

## 1. Test overview

| Attribute        | Value                                           |
| ---------------- | ----------------------------------------------- |
| Application      | CityLights – W3C Before and After Demonstration |
| Test scope       | Selected Home Page keyboard interactions        |
| Test type        | Manual accessibility testing                    |
| Test basis       | WCAG 2.0                                        |
| Browser          | Google Chrome                                   |
| Operating system | Windows 11                                      |
| Execution date   | December 30, 2026                               |
| Executed by      | Ibtesam Bashir Gwasem                           |

## 2. Test execution results

| Test ID                                        | Success criterion   | Level | Before (inaccessible) | After (accessible) |
| ---------------------------------------------- | ------------------- | ----- | --------------------- | ------------------ |
| [ACC-001](test-cases/ACC-001_On_Input.md)      | 3.2.2 On Input      | A     | Fail                  | Pass               |
| [ACC-002](test-cases/ACC-002_Focus_Visible.md) | 2.4.7 Focus Visible | AA    | Fail                  | Pass               |

| Metric     | Before | After | Total |
| ---------- | -----: | ----: | ----: |
| Executions |      2 |     2 |     4 |
| Passed     |      0 |     2 |     2 |
| Failed     |      2 |     0 |     2 |
| Pass rate  |     0% |  100% |   50% |

The pass rates refer only to the two selected test scenarios on each version.

## 3. Defect summary

| Defect ID                                                                   | Description                                                                    | Before     | After          |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ---------- | -------------- |
| [ACC-DEF-001](defect-reports/ACC-DEF-001_Unexpected_Dropdown_Navigation.md) | Unexpected navigation when changing the dropdown selection using the keyboard. | Reproduced | Not reproduced |
| [ACC-DEF-002](defect-reports/ACC-DEF-002_Missing_Visible_Keyboard_Focus.md) | Missing visible keyboard focus on selected content links.                      | Reproduced | Not reproduced |

Two known accessibility defects were reproduced on the inaccessible version. Neither defect was reproduced during confirmation testing on the accessible version.

## 4. Conclusion

The accessible version allowed the dropdown selection to be changed without unexpected navigation and displayed visible keyboard focus on the selected content links. Both confirmation tests passed.

The project demonstrates the manual testing process, including test case design, defect reproduction, evidence collection, and confirmation testing. The test results are limited to the selected scenarios; a comprehensive WCAG audit was not performed.
