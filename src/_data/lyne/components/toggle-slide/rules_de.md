## Regeln.
* Den Toggle-Slide nur einsetzen, wenn eine bewusste Handlung nötig ist. Für einfache Ein/Aus-Einstellungen den [Toggle-Check](/de/design-system/lyne/components/toggle-check/) und für Auswahlen in Formularen, die erst nach dem Absenden gelten, die [Checkbox](/de/design-system/lyne/components/checkbox/) verwenden.
* Die Beschriftungen beschreiben klar, welche Aktion beim Aktivieren und Deaktivieren ausgeführt wird.
* Damit auch bei der Bedienung mit Tastatur oder Screenreader eine bewusste Bestätigung möglich ist, einen Bestätigungsdialog vorsehen. Beim Schieben mit Zeiger oder Touch wird dieser Dialog nicht angezeigt.
* Die sichtbaren Beschriftungen sind für Screenreader nicht zugänglich. Deshalb immer einen zugänglichen Namen mit `aria-label` oder `aria-labelledby` setzen. Bei Bedarf Aktion und Konsequenzen zusätzlich beschreiben.
