# ACC-DEF-001 – Unexpected navigation when changing the dropdown selection

## 1. Defect details

| Attribute | Value |
| --- | --- |
| Defect ID | ACC-DEF-001 |
| Related test case | [ACC-001](../test-cases/ACC-001_On_Input.md) |
| Application | CityLights – W3C Before and After Demonstration |
| Affected page | Inaccessible Home Page |
| Affected component | Quickmenu dropdown |
| Test type | Accessibility testing |
| Success criterion | WCAG 2.0 – 3.2.2 On Input |
| Conformance level | A |
| Browser | Google Chrome |
| Operating system | Windows 11 |
| Reported by | Ibtesam Bashir Gwasem |
| Date | December 30, 2026 |
| Status | Reproduced in Before version; not reproduced in After version |

## 2. Description

Changing the Quickmenu dropdown selection using the keyboard causes
unexpected navigation.

## 3. Steps to reproduce

1. Open the [Inaccessible Home Page](https://www.w3.org/WAI/demos/bad/before/home.html).
2. Press Tab until keyboard focus reaches the Quickmenu dropdown.
3. With the dropdown collapsed, press Down Arrow once.

## 4. Expected result

The user can change the dropdown selection without being unexpectedly
redirected to another page.

## 5. Actual result

Pressing Down Arrow selects Broadcasting and immediately redirects
the user to https://www.w3.org/WAI/demos/bad/offsite.html without
prior warning or confirmation.

## 6. User impact

A keyboard user who wants to select Education, the second topic,
may be redirected when attempting to move through the first option.
Unexpected navigation may also disorient users with visual or
cognitive disabilities.

## 7. Confirmation testing and comparison

I tested the dropdown selection on the
[Accessible Home Page](https://www.w3.org/WAI/demos/bad/after/home.html)
and compared its behaviour with the Inaccessible Home Page.

| User action | Inaccessible Home Page | Accessible Home Page |
| --- | --- | --- |
| Press Down Arrow | Broadcasting is selected and automatic navigation occurs. | Broadcasting is selected and the user remains on the Home Page. |
| Activate Go button | Not available. | Navigation occurs after confirmation. |

**Test result:** Pass. Changing the dropdown selection no longer
caused unexpected navigation.

## 8. Defect resolution

The Accessible Home Page addresses the issue by providing a
separate Go button, allowing users to confirm their selection
before navigation.

## 9. Evidence

- [Before – Unexpected navigation](../evidence/ACC-001_01_Before_Unexpected_Navigation.png)
- [After – Broadcasting selected while remaining on the Home Page](../evidence/ACC-001_02_After_Option_Selected.png)
- [After – Navigation after confirmation](../evidence/ACC-001_03_After_Confirmed_Navigation.png)

## 10. Reference

[WCAG 2.0 – Success Criterion 3.2.2 On Input](https://www.w3.org/TR/WCAG20/#consistent-behavior-unpredictable-change)
