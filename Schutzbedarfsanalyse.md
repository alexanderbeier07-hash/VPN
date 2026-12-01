## Schutzbedarfskategorien

| Kategorie | Beschreibung |
|---|---|
| **Normal** | Die Schadensauswirkungen sind begrenzt und überschaubar. |
| **Hoch** | Die Schadensauswirkungen können beträchtlich sein. |
| **Sehr hoch** | Die Schadensauswirkungen können existenzbedrohend bzw. katastrophal sein. |

## 1. Zielobjekt: Virtualisierungshost

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Ein Angreifer errät das schwache Admin-Passwort der Management-Oberfläche (z. B. Proxmox-Web-UI / Hyper-V-Manager), die aus dem Büronetz erreichbar ist. Er kopiert die Festplatten-Images und Snapshots aller VMs. | Offenlegung sämtlicher Daten aller VMs, inkl. VPN-Schlüssel, Benutzerkonten und Kundendaten; möglicher DSGVO-Verstoß mit Meldepflicht. | Kumulationseffekt: Wer den Host kontrolliert, hat Zugriff auf alle VMs. |
| **Integrität** | Hoch | Ransomware gelangt über einen kompromittierten Admin-PC auf den Host und verschlüsselt den Datastore. Alternativ ändert ein Angreifer die Konfiguration der virtuellen Switches, sodass Netzsegmente nicht mehr getrennt sind. | Alle VMs sind unbrauchbar oder manipuliert. Die Netztrennung wird unbemerkt umgangen, und die Wiederherstellung ist sehr aufwendig. | Manipulationen am Host wirken sich auf alle Gastsysteme aus und sind aus den VMs heraus kaum erkennbar. |
| **Verfügbarkeit** | Sehr hoch | Der RAID-Controller oder das Netzteil des Hosts fällt aus. Es gibt keine USV und keinen zweiten Host (kein Cluster/Failover). | Alle VMs fallen gleichzeitig aus, auch VPN-Server und Domänencontroller. Kein Mitarbeitender kann remote arbeiten, bis die Hardware ersetzt ist (ggf. mehrere Tage). | Single Point of Failure; Kumulationseffekt durch viele kritische Dienste auf einer Hardware. |

## 2. Zielobjekt: Virtuelle Maschinen (VMs)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Backups und Snapshots der VPN-Server-VM liegen unverschlüsselt auf einem NAS mit Freigabe für alle Mitarbeitenden. Ein Praktikant kopiert eine Sicherung. | Private Keys und Zertifikate des VPN-Servers werden offengelegt. Angreifer können sich als legitimer Server ausgeben oder eigene Clients einrichten. | Die VMs verarbeiten Zugangsdaten und personenbezogene Daten; ihre Offenlegung hat erhebliche Folgen. |
| **Integrität** | Hoch | Ein Admin setzt den Domänencontroller auf einen alten Snapshot zurück (USN-Rollback). Oder ein Angreifer mit Adminrechten in der VPN-VM fügt einen eigenen VPN-Peer hinzu und lockert Firewall-Regeln. | Inkonsistente Benutzerdatenbank und fehlerhafte Anmeldungen; dauerhafter, unbemerkter Zugang für den Angreifer ins Firmennetz. | Falsche Konfigurationen oder Daten in zentralen Diensten wirken sich auf das gesamte Netz aus. |
| **Verfügbarkeit** | Hoch | Vergessene Snapshots füllen den Datastore vollständig, und die VMs frieren ein. Oder ein fehlerhaftes Update startet die VPN-VM nicht mehr. | Der VPN-Zugang ist für mehrere Stunden nicht verfügbar; Homeoffice-Arbeit ruht. Die Wiederherstellung aus dem Backup kostet Zeit. | Ein Ausfall von mehr als einem halben Arbeitstag beeinträchtigt die Geschäftsprozesse spürbar. |

## 3. Zielobjekt: VPN-Tunnel

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Ein Mitarbeitender verbindet sich im Hotel-WLAN. Der Tunnel nutzt veraltete Verfahren (z. B. PPTP oder einen schwachen Pre-Shared Key), oder durch falsches Split-Tunneling läuft Firmenverkehr am Tunnel vorbei. | Ein Angreifer im selben WLAN schneidet Zugangsdaten, E-Mails und Dateiinhalte mit. | Über den Tunnel werden vertrauliche Firmen- und Kundendaten über unsichere, öffentliche Netze übertragen. |
| **Integrität** | Hoch | Ein Angreifer betreibt einen gefälschten Access Point und gibt sich als VPN-Gateway aus (Man-in-the-Middle), weil der Client das Serverzertifikat nicht prüft. | Datenpakete werden verändert oder Schadcode wird eingeschleust; der Client verbindet sich mit einem falschen Server. | Ohne Integritätsschutz ist nicht sicher, dass Daten unverändert und vom richtigen Kommunikationspartner ankommen. |
| **Verfügbarkeit** | Hoch | Das Serverzertifikat läuft unbemerkt ab, oder eine DDoS-Attacke trifft die öffentliche IP bzw. den VPN-Port. Alternativ fällt der Internetanschluss des Standorts aus. | Keine Remote-Verbindungen mehr möglich; Homeoffice und Außendienst können nicht auf interne Systeme zugreifen. | Der VPN-Tunnel ist der einzige Zugangsweg für Remote-Mitarbeitende. |

## 4. Zielobjekt: Clients

### 4.1 Windows-Clients (Notebooks)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Ein Notebook wird im Zug gestohlen. Die Festplatte ist nicht mit BitLocker verschlüsselt, und das VPN-Profil mit gespeicherten Zugangsdaten ist eingerichtet. | Der Dieb liest lokale Dokumente aus und kann sich ggf. per VPN ins Firmennetz verbinden. | Notebooks verlassen das Firmengelände und speichern vertrauliche Daten und Zugangsdaten lokal. |
| **Integrität** | Hoch | Ein Mitarbeitender öffnet einen Phishing-Anhang. Wegen lokaler Adminrechte installiert sich Malware, die sich über den aktiven VPN-Tunnel im Firmennetz ausbreitet (Lateral Movement). | Manipulierte oder verschlüsselte Daten auf Servern; der Client wird zum Einfallstor für das ganze Netz. | Ein über VPN verbundener Client gilt als Teil des internen Netzes; seine Kompromittierung betrifft auch Server. |
| **Verfügbarkeit** | Normal | Ein fehlerhaftes Windows-Update führt zu einer Bootschleife, oder das Display des Notebooks ist defekt. | Ein einzelner Mitarbeitender kann für einige Stunden bis einen Tag nicht arbeiten. | Ein Ersatzgerät ist kurzfristig verfügbar; der Ausfall betrifft nur eine Person. |

### 4.2 Android-Clients (Smartphones)

| Schutzziel | Schutzbedarf | Realitätsnahes Szenario | Mögliche Auswirkungen | Begründung |
|---|---|---|---|---|
| **Vertraulichkeit** | Hoch | Das Diensthandy geht in der Bahn verloren. Es hat keine Displaysperre, und das VPN ist als „Always-on“ mit gespeicherten Zugangsdaten eingerichtet. | Der Finder hat Zugriff auf E-Mails, Kontakte und Kundendaten und über den VPN-Tunnel direkt ins Firmennetz. | Mobilgeräte gehen leicht verloren und enthalten dienstliche Daten und Zugänge. |
| **Integrität** | Hoch | Ein Nutzer installiert eine App aus einer inoffiziellen Quelle (Sideloading), die Schadcode enthält. Das Gerät erhält keine Android-Sicherheitsupdates mehr. | Die Malware liest Daten aus, verändert sie oder missbraucht die VPN-Verbindung für Angriffe auf interne Systeme. | Ein manipuliertes Gerät mit VPN-Zugang gefährdet die Integrität interner Systeme. |
| **Verfügbarkeit** | Normal | Der Akku ist leer, oder das Display bricht nach einem Sturz. | Der Mitarbeitende ist mobil kurzzeitig nicht erreichbar; die Arbeit ist über das Notebook weiter möglich. | Es gibt Ausweichmöglichkeiten (Notebook, Festnetz); der Ausfall betrifft nur eine Person. |

## 5. Zusammenfassung

| Zielobjekt | Vertraulichkeit | Integrität | Verfügbarkeit |
|---|---|---|---|
| Virtualisierungshost | Hoch | Hoch | Sehr hoch |
| Virtuelle Maschinen | Hoch | Hoch | Hoch |
| VPN-Tunnel | Hoch | Hoch | Hoch |
| Windows-Clients | Hoch | Hoch | Normal |
| Android-Clients | Hoch | Hoch | Normal |
