## Rules.
* Use the toggle slide only when a deliberate action is needed. For simple on/off settings, use the [toggle check](/en/design-system/lyne/components/toggle-check/); for selections in forms that only apply after submission, use the [checkbox](/en/design-system/lyne/components/checkbox/).
* The labels clearly describe the actions performed when activating and deactivating the control.
* Provide a confirmation dialog so that keyboard and screen reader users can also deliberately confirm the action. This dialog is not shown when sliding with a pointer or touch.
* The visible labels are not available to screen readers. Always provide an accessible name using `aria-label` or `aria-labelledby`. If needed, also describe the action and its consequences.
