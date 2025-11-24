# Home Assistant Konfiguration & Blueprints 🏠✨

Willkommen in meinem Home Assistant Repository! Hier teile ich meine selbst erstellten Blueprints, Automatisierungen und Skripte, die ich für mein Smart Home nutze.

Ich nutze Home Assistant, um meinen Alltag effizienter zu gestalten – von der Heizungssteuerung bis hin zu speziellen Automatisierungen für die Freiwillige Feuerwehr.

🔗 **Mehr Details zu meinen Projekten findest du auf [meiner Webseite](https://max-ramacher.de).**

---

## 🛠 Blueprints

Hier findest du meine Blueprints zum direkten Importieren.

### 🌡️ Smarte Fenstersteuerung (Heizung & Alarm)
*Datei: [`blueprints/smart_fenster_klima.yaml`](blueprints/smart_fenster_klima.yaml)*

Dieser Blueprint verknüpft Fenstersensoren direkt mit dem Thermostat.
* **Funktion:** Sobald ein Fenster geöffnet wird, speichert das System den aktuellen Heizstatus („Snapshot“) und schaltet die Heizung aus.
* **Wiederherstellung:** Nach dem Schließen kehrt das Thermostat automatisch zur vorherigen Einstellung zurück.
* **Alarm:** Ein Timer warnt per Benachrichtigung, falls das Lüften vergessen wurde.

[![In Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/MaggesMitX/homeassistant/blob/main/blueprints/smart_fenster_klima.yaml)

---

## 🚒 Feuerwehr Alarmierung (Alamos FE2)

*Ordner: [`alamos/`](alamos/)*

Als Mitglied der Freiwilligen Feuerwehr habe ich eine Automation erstellt, die mit der **Alamos FE2** Software kommuniziert.

* **Logic:** Wenn ein Alarm per Webhook eingeht, wartet Home Assistant darauf, dass ich das Haus verlasse (Türsensor/Device Tracker).
* **Rückmeldung:** Daraufhin wird automatisch eine "Komme"-Rückmeldung an die Einsatzsoftware gesendet.
* **Benachrichtigung:** Ich erhalte eine Bestätigung auf mein Handy, ob die Rückmeldung erfolgreich (HTTP 200) war.

---

## 📂 Ordnerstruktur

* **/blueprints**: Wiederverwendbare Vorlagen für Automatisierungen.
* **/alamos**: Spezifische Konfiguration als Package für die Feuerwehr-Anbindung.
* **/automations**: Weitere YAML-Automatisierungen.

## 🚀 Nutzung

Fühl dich frei, den Code für dein eigenes Smart Home zu nutzen oder anzupassen.
Wenn du Fehler findest oder Verbesserungsvorschläge hast, erstelle gerne ein "Issue".
