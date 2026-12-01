
# VPN-Vergleich: OpenVPN vs. Tailscale vs. WireGuard

## 1. Allgemeiner Vergleich

| Kriterium | OpenVPN | Tailscale | WireGuard |
|---|---|---|---|
| Art der Lösung | VPN-Protokoll und Software | VPN-Dienst auf WireGuard-Basis | VPN-Protokoll |
| Funktionsweise | Client-Server | Mesh-VPN | Peer-to-Peer |
| Architektur | Zentraler VPN-Server | Dezentrales Mesh mit zentraler Verwaltung | Direkte Peer-Verbindungen |
| Open Source | Ja | Clients ja, Control Plane proprietär | Ja |
| Betriebssysteme | Windows, Linux, macOS, iOS, Android | Windows, Linux, macOS, iOS, Android | Windows, Linux, macOS, iOS, Android |
| Geschwindigkeit | Gut | Sehr gut | Sehr gut |
| CPU-Auslastung | Eher höher | Niedrig | Niedrig |
| Skalierbarkeit | Hoch | Hoch | Abhängig von der Verwaltung |
| Wartungsaufwand | Mittel bis hoch | Gering | Mittel bis hoch |

## 2. Sicherheit und Verschlüsselung

| Kriterium | OpenVPN | Tailscale | WireGuard |
|---|---|---|---|
| Sicherheitsniveau | Sehr hoch | Sehr hoch | Sehr hoch |
| Verschlüsselung | TLS und AES oder ChaCha20 | WireGuard mit ChaCha20 | ChaCha20 |
| Authentifizierung | Zertifikate, Benutzername und Passwort | Geräteidentität und Identitätsanbieter | Public-/Private-Key |
| Multi-Faktor-Authentifizierung (MFA) | Über zusätzliche Systeme möglich | Über Identitätsanbieter | Nicht integriert |
| Zertifikatsverwaltung | Ja | Nicht klassisch erforderlich | Nein |
| Schlüsselverwaltung | Über PKI und Zertifikate | Automatisiert und zentral verwaltet | Manuell |
| Schlüsselrotation | Abhängig von der Konfiguration | Automatische Schlüsselrotation | Nicht standardmäßig |
| Zero-Trust-Unterstützung | Über zusätzliche Konfiguration | Integrierte Zugriffskontrolle | Über externe Firewall-Regeln |
| Zugriffskontrolle | Server und Firewall | ACLs und Grants | AllowedIPs und Firewall |
| Protokollierung | Serverseitig | Zentral und über Clients | Über Betriebssystem und externe Tools |
| Geräte sperren | Zertifikate oder Benutzer deaktivieren | Geräte zentral entfernen oder sperren | Öffentlichen Schlüssel entfernen |
| Angriffsfläche | Größerer Funktionsumfang | Abhängig von Client und Control Plane | Kleine Codebasis |

## 3. Benutzerkonten und Verwaltung

| Kriterium | OpenVPN | Tailscale | WireGuard |
|---|---|---|---|
| Benutzerkonten | Ja | Ja | Nein |
| Benutzername und Passwort | Ja | Über Identitätsanbieter | Nein |
| Anmeldung über Google | Über Zusatzintegration | Ja | Nein |
| Anmeldung über Microsoft | Über Zusatzintegration | Ja | Nein |
| LDAP-Unterstützung | Über Integration | Über Identitätsanbieter | Nein |
| RADIUS-Unterstützung | Ja, über Integration | Nicht direkt integriert | Nein |
| Gruppenverwaltung | Über Zusatzsysteme | Ja | Manuell |
| Benutzerrechte | Ja | Ja | Über Netzwerkregeln |
| Geräteverwaltung | Über Server und Zertifikate | Zentrale Verwaltungsoberfläche | Manuell |
| Benutzer deaktivieren | Ja | Ja | Schlüssel entfernen |
| Verwaltung mehrerer Geräte | Möglich | Sehr einfach | Manuell |
| Zentrale Administration | Ja | Ja | Nicht integriert |

## 4. Installation und Konfiguration

| Kriterium | OpenVPN | Tailscale | WireGuard |
|---|---|---|---|
| Installationsaufwand | Mittel bis hoch | Sehr gering | Mittel |
| Server erforderlich | Ja | Nicht zwingend eigener Server | Ja, bei klassischem Fernzugriff |
| Installation auf Linux | Ja | Ja | Ja |
| Installation auf Windows | Ja | Ja | Ja |
| Einrichtung von Schlüsseln | Zertifikate und Schlüssel | Automatisiert | Manuell |
| Konfigurationsdateien | Ja | Normalerweise automatisch | Ja |
| Routerkonfiguration | Meist erforderlich | Meist nicht erforderlich | Häufig erforderlich |
| Firewall-Konfiguration | Ja | Meist automatisch | Ja |
| Portfreigaben | Normalerweise erforderlich | Meist nicht erforderlich | Häufig erforderlich |
| Updates | Manuell oder automatisiert | Client-Updates | Manuell oder über Paketverwaltung |
| Dokumentationsaufwand | Mittel bis hoch | Gering bis mittel | Mittel |

## 5. Netzwerk und Verbindung

| Kriterium | OpenVPN | Tailscale | WireGuard |
|---|---|---|---|
| NAT-Traversal | Über erreichbaren Server | Automatisch | Zusätzliche Konfiguration |
| Direkte Geräteverbindung | Über VPN-Server | Ja, wenn möglich | Ja |
| Relay-Unterstützung | Über VPN-Server | Ja, über DERP | Nicht integriert |
| Split-Tunneling | Ja | Ja | Ja, über AllowedIPs |
| Site-to-Site-VPN | Ja | Ja | Ja, manuell |
| IPv4-Unterstützung | Ja | Ja | Ja |
| IPv6-Unterstützung | Ja | Ja | Ja |
| DNS-Verwaltung | Konfigurierbar | Integriert | Manuell |
| Netzwerksegmentierung | Über Routing und Firewall | Über ACLs und Grants | Über Routing und Firewall |
| Verbindung bei Serverausfall | Abhängig von Redundanz | Abhängig von Dienst und Verbindung | Andere Peers können weiterarbeiten |
| Remote-Zugriff | Ja | Ja | Ja |

## 6. Kosten und Datenschutz

| Kriterium | OpenVPN | Tailscale | WireGuard |
|---|---|---|---|
| Grundsoftware | Kostenlos | Kostenloser Einstieg | Kostenlos |
| Kostenpflichtige Version | Access Server mit Lizenzmodell | Geschäftstarife | Keine |
| Selbst hostbar | Ja | Über Headscale als alternative Control Plane | Ja |
| Externer Anbieter notwendig | Nein | Für den Standardbetrieb ja | Nein |
| Datenübertragung verschlüsselt | Ja | Ja, Ende-zu-Ende | Ja |
| Abhängigkeit von externen Diensten | Gering | Höher | Sehr gering |
| Datenschutzkontrolle | Hoch bei eigenem Betrieb | Abhängig von Anbieter und Konfiguration | Hoch bei eigenem Betrieb |
| Serverwartung | Eigenständig | Teilweise durch Anbieter | Eigenständig |
| Lizenzmodell | Open Source und kommerziell | Freemium und kommerziell | Open Source |

## 7. IT-Sicherheit und BSI-Grundschutz

| Sicherheitsaspekt | OpenVPN | Tailscale | WireGuard |
|---|---|---|---|
| Zugriffskontrolle | Benutzer und Zertifikate | ACLs und Grants | Schlüssel und Firewall |
| Authentifizierung | Zertifikate und MFA möglich | Identitätsanbieter und MFA | Schlüsselbasiert |
| Schlüsselmanagement | PKI-Verwaltung | Zentral verwaltet | Manuell |
| Patchmanagement | Regelmäßige Updates erforderlich | Client- und Dienstupdates | Regelmäßige Updates erforderlich |
| Protokollierung | Serverlogs | Verwaltungs- und Clientlogs | Externe Protokollierung |
| Notfallmanagement | Backup und Ersatzserver | Abhängigkeit vom Dienst berücksichtigen | Eigene Backup- und Wiederherstellungsstrategie |
| Netzwerksegmentierung | Über Firewall und Routing | Über Zugriffskontrollregeln | Über Firewall und Routing |
| Benutzer-Offboarding | Konto und Zertifikat sperren | Benutzer und Geräte entfernen | Schlüssel entfernen |
| Auditierbarkeit | Über Logs und Konfiguration | Über Admin-Protokolle und Logs | Über externe Protokollierung |
| Datenschutz | Bei eigenem Betrieb gut kontrollierbar | Anbieterabhängigkeit berücksichtigen | Bei eigenem Betrieb gut kontrollierbar |

## 8. Bewertung für den IT-Einsatz

Bewertung von 1 bis 5 Sternen. Die Werte sind eine qualitative Einschätzung und keine unabhängige Sicherheitszertifizierung.

| Bewertungskriterium | OpenVPN | Tailscale | WireGuard |
|---|---|---|---|
| Sicherheit | 5/5 | 5/5 | 5/5 |
| Einrichtung | 3/5 | 5/5 | 3/5 |
| Benutzerverwaltung | 4/5 | 5/5 | 2/5 |
| Geräteverwaltung | 4/5 | 5/5 | 2/5 |
| Geschwindigkeit | 4/5 | 5/5 | 5/5 |
| Wartungsfreundlichkeit | 3/5 | 5/5 | 3/5 |
| Kontrolle über Infrastruktur | 5/5 | 3/5 | 5/5 |
| Datenschutzkontrolle bei Eigenbetrieb | 5/5 | 3/5 | 5/5 |
| Eignung für kleine IT-Teams | 4/5 | 5/5 | 4/5 |

## 9. Fazit und Empfehlung

| VPN-Lösung | Vorteile | Nachteile | Geeigneter Einsatz |
|---|---|---|---|
| OpenVPN | Umfangreiche Konfiguration, Zertifikate, Benutzerverwaltung und hohe Kontrolle | Aufwendigere Einrichtung und Wartung | Unternehmen und klassische VPN-Infrastrukturen |
| Tailscale | Einfache Installation, zentrale Verwaltung, automatische Verbindungen und Zugriffskontrolle | Abhängigkeit von externer Control Plane | Kleine IT-Teams, Homeoffice und Serveradministration |
| WireGuard | Schnell, schlank, kostenlos und vollständig selbst betreibbar | Keine integrierte Benutzerverwaltung und höherer manueller Aufwand | Proxmox, Linux-Server und eigene Netzwerkinfrastrukturen |

**Gesamtempfehlung:**

- OpenVPN eignet sich besonders für klassische Unternehmensnetzwerke.
- Tailscale eignet sich besonders für kleine Teams, die eine einfache und zentrale Verwaltung benötigen.
- WireGuard eignet sich besonders für Administratoren, die maximale Kontrolle über ihre eigene VPN-Infrastruktur wünschen.
