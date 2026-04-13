# Deutsche Post Direkt *ADDRESSFACTORY* für Shopware 6

Das *ADDRESSFACTORY* System von Deutsche Post Direkt erlaubt es Ihnen, Ihre Adressdaten von Deutsche Post Direkt korrigieren, anreichern und um Dubletten bereinigen zu lassen.

Das Modul *Addressfactory* für Shopware 6 ermöglicht Ihnen die automatische Analyse und Korrektur von Versand-Adressen in Ihrem Shopsystem durch den Service von Deutsche Post Direkt.

## Inhaltsverzeichnis

[[_TOC_]]

## Hinweise zur Verwendung des Moduls

### Zugangsdaten

Das Modul kommuniziert mit dem Service *ADDRESSFACTORY DIRECT* von Deutsche Post Direkt. Zur Nutzung sind entsprechende Zugangsdaten notwendig, welche Sie von Deutsche Post Direkt erhalten.

Weitere Informationen: https://www.deutschepost.de/de/d/deutsche-post-direkt/addressfactory.html

Das Modul verfügt nicht über einen Sandbox-Modus. Es sind in jedem Fall Zugangsdaten erforderlich.

### Installation

Installieren Sie das Modul gemäß der Anweisungen in der Datei *README.md*, die Sie im Modulpackage finden. Achten Sie darauf, alle Anweisungen exakt zu befolgen und keine Schritte zu überspringen.

Informationen zu Systemvorraussetzungen finden Sie in diesen Dateien im Modulpackage:

- `README.md`
- `composer.json`

Im Zweifelsfall sind die Versionsangaben in der Datei *composer.json* maßgeblich.

### Deinstallation

Befolgen Sie die Anleitung aus der Datei *README.md*, um das Modul zu deinstallieren. Die Datei *README.md* ist im Package enthalten.

## Konfiguration

Die Konfigurations-Einstellungen finden Sie im Shopware 6 Adminpanel unter:

```
Einstellungen → Konfiguration → System → Plugins → Deutsche Post Direkt Addressfactory → … → Konfiguration
```

Im diesem Konfigurationsbereich können folgende Einstellungen vorgenommen werden:

### ADDRESSFACTORY Nutzerdaten

- *Api Benutzer*: Geben Sie den Nutzernamen ein, den Sie von Deutsche Post Direkt erhalten haben, siehe [Zugangsdaten](#zugangsdaten).
- *Api Passwort*: Geben Sie das Passwort für den o.g. Nutzer ein.
- *Konfigurationsname*: Tragen Sie hier den Name der gewünschten Abgleich-Konfiguration ein, den sie von Deutsche Post Direkt erhalten haben.
- *Mandanten-Name*: Falls Sie die API-Anfragen dieses Moduls einem bestimmten Mandanten zuordnen möchten, tragen Sie hier den Benutzer des Mandanten ein.
- *API-Zugriff testen*: Führt einen Test-Request gegen die API mit den aktuell angegebenen Nutzerdaten durch, um deren Korrektheit zu prüfen. 

### Automatische Analyse

- *Neue Bestellungen*: Entscheiden Sie, ob die Analyse nur manuell, automatisch via Cron oder automatisch bei Bestellungsabschluss durchgeführt werden soll.

> Nutzen Sie die Option "Analyse bei Bestellungsabschluss" nur, falls im Zusammenhang mit "Analyse via Cron" Probleme auftreten. Wenden Sie sich zuvor an unseren [Support](#technischer_support).

- *Unzustellbare Bestellungen automatisch stornieren*: Wenn aktiviert, werden unzustellbare Bestellungen automatisch nach der Adressanalyse storniert.
- *Versandadresse automatisch aktualisieren*: Wenn aktiviert, wird die Versandadresse falls möglich automatisch nach der Adressanalyse korrigiert.

## Modulnutzung

Das Modul stellt im Adminpanel in der Bestellungsübersicht eine separate Spalte *Versandadressen - Prüfungsstatus* bereit.

Die möglichen Einträge sind:

- Nicht geprüft (Manuelle Analyse oder keine deutsche Adresse)
- Ausstehend (Nur bei "Analyse via Cron")
- Unzustellbar
- Zustellbar
- Möglicherweise zustellbar
- Korrektur empfohlen
- Adresse korrigiert
- Analyse fehlgeschlagen

### Die ADDRESSFACTORY DIRECT Infobox

Die *ADDRESSFACTORY DIRECT* Infobox ist die zentrale Schaltstelle für die Funktionen des *Addressfactory*-Moduls für einzelne Bestellungen. Um die Infobox zu finden, navigieren Sie zur Bestellungs-Detailseite.

```
Bestellungen → Übersicht → Anzeigen
```

Dort finden Sie unter der Versand-Adresse die *ADDRESSFACTORY DIRECT* Infobox. Falls bereits eine *ADDRESSFACTORY* Analyse durchgeführt wurde, werden hier die Ergebnisse angezeigt.

Dazu gehören die folgenden Elemente:

Zunächst sehen Sie eine Zusammenfassung der Zustellbarkeitswahrscheinlichkeit in Form einer Zustellbarkeits-*Aussage*. Dies sind die möglichen *Ergebnisse* und ihre Bedeutung:

*Versandaddresse zustellbar*: Die Adresse ist zustellbar, der Empfänger ist *ADDRESSFACTORY* bekannt
- *Möglicherweise zustellbar*: Die Adresse ist postalisch korrekt, aber der Empfänger ist *ADDRESSFACTORY* nicht bekannt 
- *Versandadresse unzustellbar*: Die Adresse ist postalisch nicht korrekt/existiert nicht oder die angefragte Person ist dort als "nicht zustellbar" bekannt
- *Korrektur empfohlen*: *ADDRESSFACTORY* hat an dieser Adresse maßgebliche Änderungen vorgenommen

Darunter sehen Sie, falls verfügbar, eine Liste von für die Zustellbarkeit relevanten Informationen. Diese Daten werden aus den Status-Schlüsseln der *ADDRESSFACTORY*-Analyse zusammengestellt. Wenn Sie den zugrunde liegenden Schlüssel erfahren möchten, halten Sie Ihren Mauszeiger einen Moment über einem Eintrag.

Falls verfügbar, wird darunter eine Vorschau der durch *ADDRESSFACTORY* korrigierten Versandadresse angezeigt. Änderungen zur Ursprungsadresse werden farbig hervorgehoben. Falls Sie diese korrigierte Adresse in die Shopware-Bestellung übernehmen möchten, wählen Sie die Schaltfläche "Automatisch korrigieren".

Außerdem stehen Ihnen in der Infobox weitere Aktionen zur Verfügung. Hier können Sie die Bestellung stornieren.

### Automatische Analyse

#### Analyse bei Bestellabschluß

Die Validierung der Versandadresse wird automatisch nach Bestellabschluß durchgeführt. Haben Sie alle Optionen in der [Konfiguration](#addressfactory_direct_einstellungen) aktiviert, wird: 

- die Adresse automatisch korrigiert sofern möglich (In diesem Falle wird der Benutzer auf der "Danke-Seite" nach Bestellabschluss mit Statusmeldung über die Adressanpassung informiert.), oder
- die Bestellung bei Unzustellbarkeit storniert.

Haben Sie keine automatische Korrektur oder Stornierung aktiviert, können Sie dies [manuell](#manuelle_adressen-analyse) vornehmen.

#### Analyse via Cron

Sie können die Versandadressen aller neu eingehenden Bestelllungen automatisiert alle 5 Minuten analysieren und je nach [Konfiguration](#addressfactory_direct_einstellungen) aktualisieren lassen.

Es wird empfohlen, den Prüfungsstatus im Auge zu behalten, um eine Anhäufung fehlgeschlagener Analysen zu vermeiden.

### Versandadresse manuell validieren

Um die Versandadresse einer einzelnen Bestellung zu validieren, navigieren Sie zur Bestellungs-Detailseite.

```
Bestellungen → Übersicht → Anzeigen
```

Dort finden Sie unter der Versandadresse die *ADDRESSFACTORY DIRECT* Infobox.

Klicken Sie auf die Schaltfläche *Versandadresse prüfen*, um die Analyse durchzuführen.

Daraufhin wird in der Infobox das Ergebnis der *ADDRESSFACTORY*-Analyse angezeigt. Sie haben nun die folgenden Möglichkeiten:

- eventuellen Korrekturvorschlag von *ADDRESSFACTORY* in Ihr Shopware-System zu übernehmen,
- die Versandadresse manuell bearbeiten, oder
- die Bestellung zu stornieren

Sie können einzelne Bestellungen auch über die Schnellaktion in der Bestellübersicht analysieren.

## Datenschutz

Das Modul sendet zur Ausführung der Adressen-Analyse persönliche Kundendaten an den Deutsche Post Direkt *ADDRESSFACTORY DIRECT* Webservice.

Die übermittelten Daten sind die Versandadresse einschließlich Vorname, Nachname, Straße, Hausnummer, Postleitzahl und Ort.

Deutsche Post Direkt erbringt die Leistungen im Bereich der Produktfamilie ADDRESSFACTORY als Auftragsverarbeiter gemäß Art. 28 DSGVO. Zu diesem Zweck wird Deutsche Post Direkt einen gesonderten Auftragsverarbeitungsvertrag gemäß Art. 28 DSGVO mit Ihnen abschließen.

## Fehlerbehebung

Die Spalte *Versandadressen-Prüfungsstatus* in der Bestellliste und die *ADDRESSFACTORY DIRECT* -Infobox der Bestelldetailseite zeigen an, wenn eine Adressen-Analyse fehlgeschlagen ist.

Sie können im Shopware Log-Verzeichnis in der Log-Datei (`var/log/postdirekt_addressfactory.log`) die Fehlerursache ermitteln.

## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ):

[postdirekt.support.netresearch.de](http://postdirekt.support.netresearch.de/)

Sollte sich das Problem damit nicht beheben lassen, können Sie das [Supportteam über das o.g. Portal kontaktieren](http://postdirekt.support.netresearch.de/support/tickets/new) oder eine Mail an postdirekt.support@netresearch.de senden.
