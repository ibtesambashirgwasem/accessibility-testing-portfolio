# CityLights Accessibility Testing

## About the project

I tested the inaccessible and accessible versions of the CityLights Home Page using manual keyboard testing based on WCAG 2.0 accessibility requirements. I reproduced two known accessibility defects, documented them and performed confirmation testing on the accessible version.

Website: W3C Before and After Demonstration

- [Inaccessible Home Page](https://www.w3.org/WAI/demos/bad/before/home.html)
- [Accessible Home Page](https://www.w3.org/WAI/demos/bad/after/home.html)

## Test cases

| Test ID                                        | WCAG 2.0 success criterion | Level | Before | After |
| ---------------------------------------------- | -------------------------- | ----- | ------ | ----- |
| [ACC-001](test-cases/ACC-001_On_Input.md)      | 3.2.2 On Input             | A     | Fail   | Pass  |
| [ACC-002](test-cases/ACC-002_Focus_Visible.md) | 2.4.7 Focus Visible        | AA    | Fail   | Pass  |

## What I tested

- Changing the dropdown selection using the keyboard.
- Unexpected navigation when selecting a dropdown option.
- Visible keyboard focus on content links during Tab navigation.
- Confirmation testing of the same scenarios on the accessible version.

## Test results

- Test cases: 2.
- Inaccessible page: 2 tests executed, 2 failed.
- Accessible page: 2 tests executed, 2 passed.
- Total test executions: 4.
- Accessibility defects: 2 reproduced and documented.

Neither defect was reproduced on the accessible version.

This website is designed to demonstrate accessibility issues. My results apply only to the selected test scenarios, not a full WCAG accessibility audit.

## Test evidence

[Before and after testing screenshots](evidence/)

## Test documentation

- [Test cases](test-cases/)
- [Defect reports](defect-reports/)
- [Test execution summary](TEST_EXECUTION_SUMMARY.md)

## Tools used

- Google Chrome
- Keyboard – manual accessibility testing

## Author

Ibtesam Bashir Gwasem
