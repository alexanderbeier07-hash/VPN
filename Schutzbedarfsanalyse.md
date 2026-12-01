# Schutzbedarfsanalyse – Privates Heimnetz mit Proxmox VE und WireGuard-VPN

## Ausgangslage

Die Umgebung wird ausschließlich privat genutzt. Es gibt keine Geschäftsprozesse, Kunden oder Mitarbeitenden. Schäden betreffen daher vor allem:

- die **Privatsphäre** der Bewohner (Fotos, Dokumente, Anwesenheitsdaten),
- die **Sicherheit des Wohnraums** (Smart-Home-Steuerung),
- **finanzielle Schäden** (z. B. Identitätsdiebstahl, Hardwareersatz),
- den **Komfort** und den **Zeitaufwand** für die Wiederherstellung.

**Aufbau laut Strukturplan:**

- **Virtualisierungshost:** Proxmox VE mit den VMs
  - Fileserver (Nextcloud-VM)
  - Monitoring für Netzwerk und Smart Home (Uptime-Kuma-VM)
  - VPN (WireGuard-VM)
  - Smart Home (z. B. Home Assistant)
- **VPN-Tunnel:** Client-to-Site-Verbindung (1:n) zwischen der WireGuard-VM und den Clients
- **Clients:** Windows-PC/-Notebook und Android-Smartphone

## Schutzbedarfskategorien (angepasst an den privaten Einsatz)

| Kategorie | Beschreibung |
|---|---|
| **Normal** | Geringe Auswirkungen, eher ein Ärgernis. Der Schaden ist schnell und mit wenig Aufwand selbst behebbar. Es werden keine sensiblen persönlichen Daten offengelegt. |
| **Hoch** | Erhebliche Beeinträchtigung der Privatsphäre oder spürbarer finanzieller Schaden. Sensible persönliche Daten werden offengelegt, oder die Wiederherstellung dauert lange. |
| **Sehr hoch** | Gefahr für die körperliche Sicherheit der Bewohner oder den Wohnraum (z. B. Einbruch), Identitätsdiebstahl in großem Umfang oder existenzieller finanzieller Schaden. |

---

## 1. Zielobjekt: Virtualisierungshost (Proxmox VE)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Zur Fernwartung wird die Proxmox-Weboberfläche (Port 8006) per Portweiterleitung im Router direkt ins Internet freigegeben. Sie bleibt dort statt nur über den VPN-Tunnel erreichbar. Ein Bot findet die Oberfläche, und das root-Passwort ist schwach. | Der Angreifer kann Backups und Festplatten aller VMs herunterladen: private Fotos und Dokumente aus Nextcloud, WireGuard-Schlüssel und Home-Assistant-Zugangsdaten. | Kumulationseffekt: Wer den Host kontrolliert, hat Zugriff auf alle VMs. Der Schutzbedarf richtet sich nach der VM mit dem höchsten Bedarf (Maximumprinzip). |
| **Integrität** | Hoch | Nach einem Systemupdate erzeugt der Host fehlerhafte Backups, die nicht mehr wiederherstellbar sind. Das fällt erst bei einem echten Ausfall auf. Alternativ werden in einer Netzwerkbrücke versehentlich das Gäste-WLAN und das interne VM-Netz verbunden. | Die Daten aller VMs lassen sich nicht wiederherstellen. Die Netztrennung ist aufgehoben, und Geräte im Gäste-WLAN erreichen Nextcloud und Home Assistant. | Fehler am Host wirken sich auf alle VMs aus und sind von den VMs aus kaum zu erkennen. |
| **Verfügbarkeit** | Hoch | Die SSD des Mini-PCs fällt aus, oder ein Stromausfall beschädigt das Dateisystem, weil keine USV vorhanden ist. Ersatzhardware muss erst bestellt werden. | Nextcloud, VPN, Monitoring und Smart-Home-Steuerung fallen gleichzeitig aus, bis die Hardware ersetzt und alles neu eingerichtet ist (mehrere Tage). | Single Point of Failure: Ein einzelner Dienst wäre nur „Normal“. Durch die Häufung aller Dienste auf einem Gerät steigt der Bedarf auf „Hoch“ (Kumulationseffekt). |

---

## 2. Zielobjekt: Virtuelle Maschinen

### 2.1 Fileserver (Nextcloud-VM)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Sehr Hoch | Ein Familienmitglied teilt ein Fotoalbum per öffentlichem Link ohne Passwort und Ablaufdatum. Der Link wird in einem Gruppenchat weitergeleitet. Zusätzlich liegen in Nextcloud eingescannte Ausweise, Steuerbescheide und Arztbriefe. | Private Fotos und persönliche Dokumente gelangen an Unbekannte. Mit Ausweiskopien und Steuerdaten ist Identitätsdiebstahl möglich. | Nextcloud speichert die sensibelsten persönlichen Daten der Haushaltsmitglieder, darunter auch Gesundheitsdaten. |
| **Integrität** | Hoch | Ein Windows-Client wird mit Ransomware infiziert. Über den Nextcloud-Sync-Client werden die verschlüsselten Dateien auf den Server synchronisiert und überschreiben dort die Originale. | Familienfotos und Dokumente aus vielen Jahren sind unbrauchbar. Sind die Backups nicht vom Host getrennt, sind sie ebenfalls betroffen. | Viele Daten sind unwiederbringlich (z. B. Fotos). Ein Verlust oder eine unbemerkte Veränderung wiegt daher schwer. |
| **Verfügbarkeit** | Normal | Ein Nextcloud-Update über den Webupdater bricht ab, und die Instanz bleibt im Wartungsmodus hängen. | Für einige Stunden bis zu einem Tag ist kein Zugriff auf die Cloud-Dateien möglich. Lokal synchronisierte Dateien bleiben auf den Clients nutzbar. | Ein vorübergehender Ausfall ist ärgerlich, hat im privaten Umfeld aber keine ernsten Folgen. |

### 2.2 Monitoring Netzwerk & Smart Home (Uptime-Kuma-VM)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Normal | Die Statusseite von Uptime Kuma ist ohne Anmeldung öffentlich erreichbar. Sie zeigt alle internen IP-Adressen, Gerätenamen und Dienste. In den Benachrichtigungseinstellungen steht zudem ein Telegram-Bot-Token. | Ein Angreifer erfährt die Struktur des Heimnetzes (welche Dienste, welche Smart-Home-Geräte) und kann über den Bot-Token gefälschte Nachrichten senden. | Es werden keine persönlichen Inhalte gespeichert. Die Informationen erleichtern aber die Vorbereitung eines Angriffs. |
| **Integrität** | Hoch | Ein Angreifer mit Zugang zur Uptime-Kuma-Oberfläche pausiert die Überwachung von WireGuard und Home Assistant oder schaltet die Benachrichtigungen ab. Alternativ meldet ein falsch konfigurierter Monitor dauerhaft „Up“, obwohl der Dienst ausgefallen ist. | Ausfälle oder Angriffe bleiben unbemerkt, z. B. ein ausgefallener Rauchmelder-Hub oder eine offline gegangene Kamera während des Urlaubs. | Das Monitoring soll Probleme beim Smart Home und im Netz melden. Falsche Statusmeldungen vermitteln eine trügerische Sicherheit. |
| **Verfügbarkeit** | Normal | Die VM startet nach einem Neustart des Hosts nicht automatisch (Option „Start at boot“ nicht gesetzt). | Für eine Weile gibt es keine Überwachung und keine Warnmeldungen. Die überwachten Dienste selbst laufen weiter. | Ein Ausfall des Monitorings beeinträchtigt keine anderen Dienste direkt und ist schnell behoben. |

### 2.3 VPN (WireGuard-VM)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Zur einfachen Einrichtung wird der QR-Code einer Client-Konfiguration als Screenshot erstellt. Dieser landet in der Google-Fotos-Cloud oder wird per Messenger verschickt. Darin steckt der private Schlüssel des Clients. | Wer den QR-Code hat, kann einen eigenen Client einrichten und sich unbemerkt in das gesamte Heimnetz verbinden. | Die VM verwaltet alle Schlüssel und Peer-Konfigurationen. Ein gestohlener Schlüssel öffnet das ganze Heimnetz. |
| **Integrität** | Hoch | Ein Angreifer mit Zugriff auf die VM fügt in der `wg0.conf` einen eigenen Peer hinzu oder erweitert die `AllowedIPs` eines Clients. So erreicht dieser Client auch die Proxmox-Oberfläche und das Smart-Home-Netz. | Ein dauerhafter, unauffälliger Zugang für Fremde entsteht. Eine bewusst eingerichtete Einschränkung der Zugriffsrechte wird ausgehebelt. | Die Konfiguration bestimmt, wer welche Bereiche des Heimnetzes erreicht. Unbemerkte Änderungen haben weitreichende Folgen. |
| **Verfügbarkeit** | Normal | Der Internetanbieter stellt den Anschluss auf DS-Lite um, es gibt keine öffentliche IPv4-Adresse mehr. Oder nach einem Routerupdate ist die Portweiterleitung für UDP 51820 verschwunden. | Von unterwegs ist kein Zugriff auf Nextcloud und Smart Home möglich. Zu Hause funktioniert alles normal weiter. | Der Fernzugriff ist Komfort und nicht lebenswichtig. Die Fehlersuche kann allerdings aufwendig sein. |

### 2.4 Smart Home (z. B. Home Assistant)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Sehr Hoch | Ein Angreifer verschafft sich Zugriff auf Home Assistant und liest den Verlauf von Bewegungsmeldern, Türkontakten, Anwesenheitserkennung (Handy-Ortung) und Kamerabildern aus. | Er erkennt genau, wann niemand zu Hause ist (z. B. Urlaub, feste Arbeitszeiten), und kann einen Einbruch gezielt planen. Kamerabilder verletzen die Privatsphäre. | Anwesenheits- und Kameradaten erlauben ein genaues Bewegungsprofil der Bewohner. |
| **Integrität**| Hoch* | Über ein gestohlenes Smartphone mit eingeloggter Home-Assistant-App öffnet jemand das Garagentor oder schaltet die Alarmfunktion ab. Oder eine fehlerhafte Automation dreht im Winter die Heizung während des Urlaubs auf 5 °C herunter. | Unbefugter Zutritt zum Haus. Frostschäden an Leitungen, Schimmelbildung oder hohe Energiekosten. | Manipulierte Steuerbefehle wirken direkt auf das Wohnumfeld. *Hinweis: Steuert Home Assistant ein Türschloss oder eine Alarmanlage, ist „Sehr hoch“ anzusetzen.* |
| **Verfügbarkeit** | Normal | Die VM hängt nach einem Update, oder der Zigbee-USB-Stick wird nach einem Neustart nicht mehr an die VM durchgereicht. | Automationen laufen nicht (Licht, Rollläden, Heizplan). Die Geräte lassen sich aber weiterhin manuell über Schalter und Thermostate bedienen. | Es gibt manuelle Ausweichmöglichkeiten; der Ausfall betrifft hauptsächlich den Komfort. |

---

## 3. Zielobjekt: VPN-Tunnel (WireGuard, Client-to-Site, 1:n)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Im WLAN eines Cafés oder Hotels ist der Tunnel als Split-Tunnel konfiguriert. DNS-Anfragen und ein Teil des Datenverkehrs laufen am Tunnel vorbei, oder der Nutzer vergisst, das VPN vor dem Zugriff auf Nextcloud zu aktivieren. | Mitlesende im WLAN sehen, welche Dienste aufgerufen werden. Ohne Tunnel ist der Zugriff auf Heimdienste ungeschützt, sofern diese direkt freigegeben sind. | Über den Tunnel werden private Dateien, Zugangsdaten und Smart-Home-Befehle über fremde, unsichere Netze übertragen. |
| **Integrität** | Hoch | Der private Schlüssel eines Clients wird gestohlen (siehe Clients). Der Angreifer verbindet sich als legitimer Peer und sendet Pakete ins Heimnetz, die als vertrauenswürdig gelten. Oder ein manipulierter DNS-Server im öffentlichen WLAN leitet die DynDNS-Adresse um. | Steuerbefehle an Smart-Home-Geräte oder Uploads in Nextcloud erscheinen echt. Das Heimnetz kann nicht zwischen dem echten Nutzer und dem Angreifer unterscheiden. | WireGuard schützt die Integrität kryptografisch, aber nur so lange, wie die Schlüssel geheim bleiben. Da es 1:n Clients gibt, steigt die Zahl der möglichen Schwachstellen. |
| **Verfügbarkeit** | Normal | Die IP-Adresse des Heimanschlusses ändert sich bei der Zwangstrennung, und das DynDNS-Update schlägt fehl. Oder im Mobilfunknetz bzw. Firmen-WLAN wird UDP 51820 blockiert. | Vorübergehend kein Fernzugriff auf Nextcloud, Monitoring und Smart Home. | Im privaten Umfeld ist ein zeitweise fehlender Fernzugriff verkraftbar. Wird Home Assistant aber nur über das VPN aus der Ferne überwacht, gibt es unterwegs keinen Einblick. |

---

## 4. Zielobjekt: Clients

### 4.1 Windows-Client (privater PC/Notebook)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Das Notebook wird aus dem Auto gestohlen. BitLocker ist nicht aktiv (häufig bei Windows Home), und die WireGuard-Konfiguration liegt als `.conf`-Datei im Download-Ordner. | Der Dieb liest lokal synchronisierte Nextcloud-Dateien und gespeicherte Browserpasswörter aus und kann sich mit der Konfigurationsdatei ins Heimnetz verbinden. | Auf dem Client liegen Kopien privater Daten und der Schlüssel für den Zugang ins Heimnetz. |
| **Integrität** | Hoch | Ein Client-PC wird gemeinsam genutzt. Ein Benutzer lädt unabsichtlich Datein, die Infostealer oder Ransomware beinhalten herunter. Das Benutzerkonto hat Administratorrechte. | Die Schadsoftware verschlüsselt lokale Daten, gelangt über den Sync-Client in die Nextcloud und erreicht über den aktiven VPN-Tunnel weitere Heimgeräte. | Ein verbundener Client gilt als Teil des Heimnetzes. Seine Kompromittierung gefährdet die Server-VMs. |
| **Verfügbarkeit** | Normal | Ein fehlerhaftes Windows-Update führt zu einer Bootschleife, oder die Festplatte des Notebooks ist defekt. | Der Rechner ist für einige Tage nicht nutzbar. Die Daten bleiben in Nextcloud erhalten. | Es gibt Ausweichgeräte (Smartphone, andere PCs im Haushalt). Der Ausfall betrifft nur ein Gerät. |

### 4.2 Android-Client (privates Smartphone)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Das Smartphone geht in der Bahn verloren. Es ist nur mit einem einfachen Muster gesperrt. WireGuard ist als „Always-on-VPN“ eingerichtet, und Nextcloud- sowie Home-Assistant-App sind angemeldet. | Der Finder sieht Fotos, Dokumente, den Standortverlauf und die Anwesenheitsdaten des Haushalts und hat über den Tunnel direkten Zugang ins Heimnetz. | Das Smartphone ist der am meisten genutzte und am leichtesten verlierbare Zugang zu allen Heimdiensten. |
| **Integrität** | Hoch | Eine App aus einer inoffiziellen Quelle (APK-Download) enthält Schadcode. Das Gerät ist älter und erhält keine Android-Sicherheitsupdates mehr. | Die Malware missbraucht die bestehende VPN-Verbindung, um Smart-Home-Befehle auszuführen oder Daten in Nextcloud zu verändern. | Ein manipuliertes Gerät mit VPN-Zugang gefährdet die Integrität aller erreichbaren Dienste im Heimnetz. |
| **Verfügbarkeit** | Normal | Der Akku ist unterwegs leer, oder das Display bricht nach einem Sturz. | Unterwegs gibt es keine Benachrichtigungen von Uptime Kuma oder Home Assistant, und Smart-Home-Geräte lassen sich nicht aus der Ferne steuern. | Ein vorübergehender Ausfall betrifft nur Komfort und Erreichbarkeit. Zu Hause funktioniert alles weiter. |

---

## 5. Zusammenfassung

| Zielobjekt | Vertraulichkeit | Integrität | Verfügbarkeit |
|---|---|---|---|
| Virtualisierungshost (Proxmox VE) | Hoch | Hoch | Hoch (Kumulationseffekt) |
| Fileserver (Nextcloud-VM) | Sehr Hoch | Hoch | Normal |
| Monitoring (Uptime-Kuma-VM) | Normal | Hoch | Normal |
| VPN (WireGuard-VM) | Hoch | Hoch | Normal |
| Smart Home (Home Assistant) | Sehr Hoch | Hoch* | Normal |
| VPN-Tunnel (Client-to-Site, 1:n) | Hoch | Hoch | Normal |
| Windows-Client | Hoch | Hoch | Normal |
| Android-Client | Hoch | Hoch | Normal |

\* „Sehr hoch“, falls Türschloss, Garagentor oder Alarmanlage über Home Assistant gesteuert werden.

**Hinweise zur Vererbung:**

- **Maximumprinzip:** Der Proxmox-Host übernimmt bei Vertraulichkeit und Integrität den höchsten Schutzbedarf seiner VMs.
- **Kumulationseffekt:** Für sich genommen haben die einzelnen VMs bei der Verfügbarkeit nur „Normal“. Da aber alle Dienste auf einer einzigen Hardware laufen, steigt der Schutzbedarf des Hosts auf „Hoch“.
- **Verteilungseffekt:** Ein einzelner Client hat bei der Verfügbarkeit nur „Normal“, weil es im Haushalt Ausweichgeräte gibt.
