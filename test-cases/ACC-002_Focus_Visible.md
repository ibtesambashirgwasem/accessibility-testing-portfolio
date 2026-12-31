# ACC-002 – Verify visible keyboard focus on content links

## 1. Test details

| Attribute | Value |
| --- | --- |
| Application | CityLights – W3C Before and After Demonstration |
| Functional area | Home page – selected content links |
| Test type | Accessibility testing |
| Execution method | Manual keyboard testing |
| Test basis | WCAG 2.0 |
| Principle | Operable |
| Guideline | 2.4 Navigable |
| Success criterion | 2.4.7 Focus Visible |
| Conformance level | AA |
| Browser | Google Chrome |
| Operating system | Windows 11 |
| Execution date | December 30, 2026 |
| Executed by | Ibtesam Bashir Gwasem |

## 2. Objective

Verify whether keyboard users can visually identify the selected
content link that has focus on each version of the Home Page.

### 2.1 Accessibility requirement

A keyboard user should be able to visually identify which
interactive element currently has focus.

## 3. Preconditions and test data

### Preconditions

- Both versions of the Home Page are available:
  - [Inaccessible Home Page](https://www.w3.org/WAI/demos/bad/before/home.html).
  - [Accessible Home Page](https://www.w3.org/WAI/demos/bad/after/home.html).
- The selected links are displayed within the CityLights demonstration.

### Test data

| Inaccessible Home Page | Accessible Home Page |
| --- | --- |
| Read More – Free Penguins | Buy Tickets |
| Read More – More City Parks | Take Survey |
| Click here – Killer bees | Killer bees |
| Click here – Onions | Onions |

## 4. Test steps and expected results

Execute the following steps on each version of the Home Page.

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open the relevant Home Page. | The Home Page is displayed. |
| 2 | Press Tab until the CityLights header dropdown receives focus. | A visible focus indicator appears. |
| 3 | Continue pressing Tab to reach the selected content links. | Each selected link displays a visible focus indicator while focused. |
| 4 | Press Tab or Shift + Tab to move between links. | The focus indicator moves with keyboard focus. |

## 5. Execution results

| Version | Actual result | Status |
| --- | --- | --- |
| Inaccessible Home Page | The dropdown displayed a black focus outline. Subsequent Tab presses did not show a visible focus indicator on selected content links; the page scrolled after the 12th Tab press following the dropdown. | Fail |
| Accessible Home Page | Visible focus indicators were observed on the corresponding content links, including the Onions and Buy Tickets links, which displayed an orange background, white text and a dark outline. The dropdown, Go button and navigation links also displayed visible focus indicators. | Pass |

The defect was reproduced on the Inaccessible Home Page.
The corresponding content links displayed visible focus during
confirmation testing on the Accessible Home Page.

## 6. Related defect

[ACC-DEF-002 – Missing visible keyboard focus on content links](../defect-reports/ACC-DEF-002_Missing_Visible_Keyboard_Focus.md)

## 7. Test evidence

- [Before – Visible focus on the dropdown](../evidence/ACC-002_01_Before_Dropdown_Focus.png)
- [Before – No visible focus after additional Tab presses](../evidence/ACC-002_02_Before_No_Visible_Focus.png)
- [After – Visible focus on Onions link](../evidence/ACC-002_03_After_Onions_Focus.png)
- [After – Visible focus on Buy Tickets link](../evidence/ACC-002_04_After_Buy_Tickets_Focus.png)

## 8. Reference

[WCAG 2.0 – 2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG20/Understanding/focus-visible.html)

Results apply only to the controls tested.
