
# **Die 5 wichtigsten Unterschiede von OpenVPN, Tailscale und WireGuard**

| Kriterium | OpenVPN | Tailscale | WireGuard |
|---|---|---|---|
| **1. Sicherheit** | TLS-Verschlüsselung und Zertifikate | WireGuard-Verschlüsselung und zentrale Identitätsverwaltung | Moderne Verschlüsselung mit ChaCha20 und Public-/Private-Keys |
| **2. Benutzerverwaltung** | Benutzerkonten, Zertifikate und externe Authentifizierung | Zentrale Verwaltung über Benutzerkonten und Identitätsanbieter | Keine integrierte Benutzerverwaltung, Schlüssel werden manuell verwaltet |
| **3. Installation** | Relativ aufwendig, Server und Zertifikate konfigurieren | Sehr einfach, Installation und Anmeldung über Konto | Mittlerer Aufwand, Server und Clients selbst konfigurieren |
| **4. Geschwindigkeit** | Gut, aber höherer Ressourcenverbrauch möglich | Sehr gut, direkte Verbindungen möglich | Sehr gut, schlankes Protokoll mit geringem Ressourcenverbrauch |
| **5. Unabhängigkeit** | Vollständig selbst betreibbar | Standardmäßig abhängig von der Tailscale-Control-Plane | Vollständig selbst betreibbar, kein externer Anbieter notwendig |



## **Unsere Entscheidung: WireGuard**

Wir entscheiden uns für WireGuard, weil es für unser Projekt die beste Kombination aus Sicherheit, Geschwindigkeit und Kontrolle über die eigene Infrastruktur bietet.

**Unsere 5 wichtigsten Gründe:**

1. **Hohe Sicherheit:** WireGuard verwendet moderne Verschlüsselungsverfahren und eine schlüsselbasierte Authentifizierung.

2. **Hohe Geschwindigkeit:** Durch den schlanken Aufbau benötigt WireGuard vergleichsweise wenige Systemressourcen und bietet eine schnelle Verbindung.

3. **Keine externen Anbieter:** Wir können unseren VPN-Server vollständig selbst auf unserem Proxmox-Server betreiben.

4. **Kostenlos und Open Source:** WireGuard ist kostenlos und der Quellcode ist öffentlich einsehbar.

5. **Lernfaktor:** Durch die manuelle Einrichtung lernen wir wichtige IT-Grundlagen wie Netzwerkkonfiguration, Routing, Firewall-Regeln und Schlüsselverwaltung.

   


## Warum haben wir uns gegen OpenVPN entschieden?

OpenVPN ist eine sichere und etablierte VPN-Lösung. Für unser Projekt haben wir uns dennoch dagegen entschieden, da der Einrichtungs- und Verwaltungsaufwand höher ist als bei WireGuard.

Insbesondere die Verwaltung von Zertifikaten und die umfangreichere Serverkonfiguration würden für unser kleines Projekt zusätzlichen Aufwand bedeuten.

Da wir unsere VPN-Infrastruktur auf einem Proxmox-Server betreiben möchten, legen wir besonderen Wert auf eine schlanke, ressourcenschonende und übersichtliche Lösung.

WireGuard erfüllt diese Anforderungen besser und ermöglicht uns gleichzeitig, wichtige Kenntnisse in den Bereichen Netzwerkkonfiguration, Routing, Firewall-Regeln und Schlüsselverwaltung zu sammeln.

**OpenVPN ist nicht grundsätzlich schlechter oder unsicherer. Es bietet jedoch mehr Funktionen und Möglichkeiten, als wir für unser aktuelles Projekt benötigen.**




## Warum haben wir uns gegen Tailscale entschieden?

Tailscale ist eine moderne und sichere VPN-Lösung, die auf WireGuard basiert. Sie bietet eine einfache Einrichtung, zentrale Benutzerverwaltung und automatische Netzwerkverbindungen.

Für unser Projekt haben wir uns dennoch gegen Tailscale entschieden, da wir unsere VPN-Infrastruktur möglichst vollständig selbst verwalten möchten.

Ein entscheidender Nachteil für unser Vorhaben ist die Abhängigkeit von der externen Tailscale-Control-Plane. Diese übernimmt wichtige Verwaltungsaufgaben wie die Gerätekoordination, Schlüsselverteilung und Zugriffskontrolle.

Außerdem möchten wir uns intensiver mit der technischen Einrichtung eines VPNs beschäftigen. Da Tailscale viele Aufgaben automatisiert, würden wir weniger praktische Erfahrungen mit Routing, Firewall-Regeln und Schlüsselverwaltung sammeln.

**Tailscale ist nicht  schlechter oder unsicherer als WireGuard. Es bietet jedoch einen höheren Automatisierungsgrad, während wir bei unserem Projekt bewusst mehr Kontrolle über die eigene Infrastruktur und deren Konfiguration behalten möchten.**

