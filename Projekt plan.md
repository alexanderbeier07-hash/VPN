# Projektplan: Aufbau einer abgesicherten VPN-Verbindung mit WireGuard und Tailscale

## 1. Ursprünglicher Projektplan

### Projektziel

Ziel des Projekts war es, eine sichere Netzwerkkommunikation zwischen unseren Clients, mobilen Endgeräten und der bestehenden Serverinfrastruktur aufzubauen.

Dazu sollte ein VPN eingerichtet werden, über das sowohl normale Clients (z. B. PCs und Laptops) als auch Smartphones von außerhalb des internen Netzwerks auf ausgewählte interne Server und Dienste zugreifen können.

Als VPN-Technologie war WireGuard vorgesehen. Der VPN-Server sollte in einer virtuellen Maschine auf dem bestehenden Proxmox-Host betrieben werden.

### Geplanter Netzwerkaufbau

- Proxmox-Host als bestehende Virtualisierungsplattform
- Separate virtuelle Maschine für den WireGuard-Server
- WireGuard als verschlüsselte VPN-Verbindung
- PCs und Laptops als VPN-Clients
- Smartphones als mobile VPN-Clients
- Zugriff auf interne Server und Dienste, beispielsweise Proxmox und Nextcloud

### Geplanter Datenfluss

```text
PC / Laptop / Smartphone
          |
          | WireGuard-VPN
          |
          v
   WireGuard-Server
      (VM auf Proxmox)
          |
          |
          v
   Internes Netzwerk
          |
          v
   Proxmox / Nextcloud
```

### Geplante Arbeitsschritte

1. Analyse der vorhandenen Netzwerkstruktur.
2. Installation einer virtuellen Maschine auf Proxmox.
3. Installation und Konfiguration von WireGuard.
4. Einrichtung des VPN-Netzwerks und der IP-Adressvergabe.
5. Erstellung individueller Schlüsselpaare für die Clients und Smartphones.
6. Einrichtung der Firewall- und Weiterleitungsregeln.
7. Konfiguration der VPN-Verbindungen auf PCs, Laptops und Smartphones.
8. Test der Verbindung und Überprüfung des Zugriffs auf interne Dienste.
9. Dokumentation der Umsetzung und Überprüfung anhand der Anforderungen des BSI-Grundschutzes.

---

## 2. Warum wir den ursprünglichen Plan geändert haben

Während der Planung und praktischen Umsetzung sind wir auf mehrere Einschränkungen gestoßen, weshalb wir unsere ursprüngliche Netzwerkarchitektur überarbeiten mussten.

### Fehlender Zugriff auf die Router-Konfiguration

Für den geplanten externen Zugriff auf unseren WireGuard-Server wäre eine Portfreigabe am Router erforderlich gewesen.

Da wir keinen Zugriff auf die Router-Konfiguration hatten, konnten wir den benötigten UDP-Port 51820 nicht selbst freigeben.

Damit war der ursprünglich geplante externe Zugriff über WireGuard nicht wie vorgesehen umsetzbar.

### Abhängigkeit vom Proxmox-Host

Da der VPN-Server direkt auf dem Proxmox-Host betrieben werden sollte, wäre die VPN-Verfügbarkeit unmittelbar an diese Infrastruktur gebunden gewesen.

Wir wollten eine Lösung schaffen, die unabhängig vom eigentlichen Proxmox-Host betrieben werden kann und gleichzeitig dauerhaft erreichbar ist.

### Entscheidung für eine angepasste Architektur

Aufgrund dieser Einschränkungen haben wir uns dazu entschieden, einen separaten Debian-Rechner als VPN-Server einzusetzen.

Auf diesem Rechner laufen sowohl WireGuard als auch Tailscale.

WireGuard übernimmt die verschlüsselte Verbindung zwischen den Clients beziehungsweise Smartphones und dem Debian-Rechner. Tailscale stellt die Verbindung zur bereits vorhandenen Serverinfrastruktur her.

### Angepasster Netzwerkaufbau

```text
PC / Laptop / Smartphone
          |
          | WireGuard
          |
          v
     Debian-Rechner
   WireGuard + Tailscale
          |
          | Tailscale
          |
          v
   Bestehende Infrastruktur
          |
          v
   Proxmox / Nextcloud
```

### Vorteile der angepassten Lösung

- Kein zusätzlicher Zugriff auf die Router-Konfiguration für die Tailscale-Verbindung zwischen den beteiligten Geräten erforderlich.
- Unabhängiger Betrieb des VPN-Servers vom Proxmox-Host.
- WireGuard und Tailscale können auf demselben Debian-Rechner betrieben werden.
- PCs, Laptops und Smartphones können weiterhin als VPN-Clients eingebunden werden.
- Die bestehende Serverinfrastruktur kann über Tailscale angebunden werden.
- Die Lösung kann schrittweise erweitert und getestet werden.

**Hinweis:** Die fehlende Router-Portfreigabe wird durch Tailscale für die Verbindung zwischen den Tailscale-Geräten umgangen. Für den externen Zugriff über WireGuard muss der Debian-Rechner selbst weiterhin über einen geeigneten Weg erreichbar sein.

---

## 3. Ergebnis der Planungsänderung

Wir haben unsere ursprüngliche Architektur nicht vollständig verworfen, sondern an die vorhandenen technischen Möglichkeiten angepasst.

Statt den WireGuard-Server direkt als virtuelle Maschine auf Proxmox zu betreiben, verwenden wir nun einen separaten Debian-Rechner als zentrale Verbindung zwischen den WireGuard-Clients und der bestehenden Tailscale-Infrastruktur.

Das ursprüngliche Ziel bleibt bestehen: Eine abgesicherte Netzwerkkommunikation zwischen Clients, Smartphones und der internen Serverinfrastruktur.
