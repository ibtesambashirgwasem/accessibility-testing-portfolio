# ACC-001 – Verify dropdown navigation on input

## 1. Test details

| Attribute | Value |
| --- | --- |
| Application | CityLights – W3C Before and After Demonstration |
| Functional area | Home page – topic navigation dropdown |
| Test type | Accessibility testing |
| Execution method | Manual keyboard testing |
| Test basis | WCAG 2.0 |
| Principle | Understandable |
| Guideline | 3.2 Predictable |
| Success criterion | 3.2.2 On Input |
| Conformance level | A |
| Browser | Google Chrome |
| Operating system | Windows 11 |
| Execution date | December 30, 2026 |
| Executed by | Ibtesam Bashir Gwasem |

## 2. Objective

Reproduce a known accessibility issue in the Inaccessible Home Page
by changing the dropdown selection using the keyboard.

Test the dropdown selection on the Accessible Home Page to verify
whether the issue has been resolved.

### 2.1 WCAG requirement in this test

| WCAG structure | Meaning for the user |
| --- | --- |
| 3 – Understandable (principle) | The user should understand how the dropdown behaves. |
| 3.2 – Predictable (guideline) | The user should not be unexpectedly redirected while selecting an option. |
| 3.2.2 – On Input (success criterion) | The user should be able to change the dropdown selection without automatic navigation, unless informed of that behaviour beforehand. |
| Level A | This is a foundational accessibility requirement. |

**Accessibility requirement:**

Changing a control's value should not automatically cause a change
of context unless the user has been informed beforehand.

**Application to this test:**

Changing the dropdown selection should not unexpectedly navigate the
user away from the Home Page.

## 3. Preconditions and test data

### Preconditions

- Both versions of the Home Page are available:
  - [Inaccessible Home Page](https://www.w3.org/WAI/demos/bad/before/home.html).
  - [Accessible Home Page](https://www.w3.org/WAI/demos/bad/after/home.html).
- The topic dropdown is displayed on both pages.

### Test data

- Dropdown option: Broadcasting (the first topic option).

## 4. Test steps and expected results

### 4.1 Inaccessible Home Page

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open the Inaccessible Home Page. | The Home Page is displayed. |
| 2 | Press Tab until the topic dropdown receives keyboard focus. | The dropdown can be reached using the keyboard. |
| 3 | With the dropdown collapsed, press Down Arrow once. | Broadcasting is selected and the Home Page remains displayed. |

### 4.2 Accessible Home Page

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open the Accessible Home Page. | The Home Page is displayed. |
| 2 | Press Tab until the topic dropdown receives keyboard focus. | The dropdown can be reached using the keyboard. |
| 3 | With the dropdown collapsed, press Down Arrow once. | Broadcasting is selected and the Home Page remains displayed. |
| 4 | Move focus to the Go button using Tab and activate it with Enter. | Navigation occurs after the user confirms the selection. |

## 5. Execution results

| Version | Actual result | Status |
| --- | --- | --- |
| Before (inaccessible) | Pressing Down Arrow selected Broadcasting and immediately redirected the user to the offsite demonstration page without confirmation. | Fail |
| After (accessible) | Pressing Down Arrow selected Broadcasting without leaving the Home Page. A separate Go button was available to confirm navigation. The offsite demonstration page was displayed after confirmation. | Pass |

The known accessibility defect was reproduced in the Inaccessible
Home Page and was not reproduced during confirmation testing on the
Accessible Home Page.

## 6. Related defect

[ACC-DEF-001 – Unexpected navigation when changing the dropdown selection](../defect-reports/ACC-DEF-001_Unexpected_Dropdown_Navigation.md)

## 7. Test evidence

- [Before – Unexpected navigation](../evidence/ACC-001_01_Before_Unexpected_Navigation.png)
- [After – Broadcasting selected while remaining on the Home Page](../evidence/ACC-001_02_After_Option_Selected.png)
- [After – Navigation after confirmation](../evidence/ACC-001_03_After_Confirmed_Navigation.png)

## 8. Reference

[WCAG 2.0 – Success Criterion 3.2.2 On Input](https://www.w3.org/TR/WCAG20/#consistent-behavior-unpredictable-change)

The results apply to this specific dropdown scenario. They do not
establish full WCAG conformance for either website version.
