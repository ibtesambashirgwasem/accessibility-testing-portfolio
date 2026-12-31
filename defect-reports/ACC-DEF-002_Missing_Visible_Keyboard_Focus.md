# ACC-DEF-002 – Missing visible keyboard focus on content links

## 1. Defect details

| Attribute | Value |
| --- | --- |
| Defect ID | ACC-DEF-002 |
| Related test case | [ACC-002](../test-cases/ACC-002_Focus_Visible.md) |
| Application | CityLights – W3C Before and After Demonstration |
| Affected page | Inaccessible Home Page |
| Affected component | Selected content links |
| Test type | Accessibility testing |
| Success criterion | WCAG 2.0 – 2.4.7 Focus Visible |
| Conformance level | AA |
| Browser | Google Chrome |
| Operating system | Windows 11 |
| Reported by | Ibtesam Bashir Gwasem |
| Date | December 30, 2026 |
| Status | Reproduced in Before version; not reproduced in After version |

## 2. Description

Selected content links do not retain a visible keyboard focus
indicator during Tab navigation.

## 3. Steps to reproduce

1. Open the [Inaccessible Home Page](https://www.w3.org/WAI/demos/bad/before/home.html).
2. Press Tab until the Quickmenu dropdown has keyboard focus.
3. Continue pressing Tab through the page content.
4. Observe the focus indicator on the selected links.

## 4. Expected result

The user can visually identify the link that currently has
keyboard focus.

## 5. Actual result

The dropdown displays a visible black outline. After moving
beyond the dropdown, no visible focus indicator appears on
selected content links, including the “Read More” and “Click here” links.
The page scrolls down after the 12th Tab press following the dropdown.

## 6. User impact

Keyboard users may not know which link they are about to
activate and may have difficulty navigating the page.

## 7. Confirmation testing and comparison

I tested the corresponding links on the
[Accessible Home Page](https://www.w3.org/WAI/demos/bad/after/home.html)
and compared the results with the Inaccessible Home Page.

| Control or area | Inaccessible Home Page | Accessible Home Page |
| --- | --- | --- |
| Header dropdown | Visible focus outline. | Visible focus indicator. |
| Selected content links | No visible focus indicator during Tab navigation. | Visible focus indicators during Tab navigation. |

**Test result:** Pass. The selected content links retained visible
keyboard focus on the Accessible Home Page. The Onions and Buy Tickets
links displayed an orange background, white text and a dark outline
when focused.

## 8. Defect resolution

The Accessible Home Page addresses the issue by retaining keyboard
focus and displaying a visible indicator on the selected links.

## 9. Evidence

- [Before – Visible focus on the dropdown](../evidence/ACC-002_01_Before_Dropdown_Focus.png)
- [Before – No visible focus after additional Tab presses](../evidence/ACC-002_02_Before_No_Visible_Focus.png)
- [After – Visible focus on Onions link](../evidence/ACC-002_03_After_Onions_Focus.png)
- [After – Visible focus on Buy Tickets link](../evidence/ACC-002_04_After_Buy_Tickets_Focus.png)

## 10. Reference

[WCAG 2.0 – 2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG20/Understanding/focus-visible.html)
