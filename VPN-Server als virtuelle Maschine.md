# Entscheidung: VPN-Server als virtuelle Maschine auf dem Proxmox-Host
Wir haben uns dazu entschieden, unseren VPN-Server als virtuelle Maschine (VM) auf unserem vorhandenen Proxmox-Host zu betreiben, anstatt dafür einen separaten Client zu verwenden.

### Dafür sprechen mehrere Gründe:
 1. Dauerhafte Verfügbarkeit: Der Proxmox-Host ist dauerhaft eingeschaltet und mit dem Netzwerk verbunden. Dadurch kann der VPN-Server jederzeit erreichbar sein.
2. Keine zusätzliche Hardware notwendig: Wir müssen keinen weiteren Laptop oder Computer anschaffen beziehungsweise dauerhaft betreiben.
3. Zentrale Verwaltung: Die virtuelle Maschine kann direkt über die Proxmox-Weboberfläche verwaltet werden. Dadurch lassen sich beispielsweise Neustarts, Backups und Ressourcenverteilung zentral steuern.
4. Ressourcenschonender Betrieb: Ein VPN-Server benötigt vergleichsweise wenig CPU- und Arbeitsspeicherleistung. Eine kleine VM reicht für unser Projekt aus.
5. Einfache Wiederherstellung: Durch die Möglichkeiten von Proxmox können wir Backups und Snapshots der VM erstellen. Bei Problemen lässt sich der VPN-Server dadurch einfacher wiederherstellen.


### Warum verwenden wir keinen separaten Client?

Ein zusätzlicher Laptop oder Client wäre für diesen Zweck weniger sinnvoll. Wir haben kein weiteres Gerät, das dauerhaft eingeschaltet, zuverlässig mit dem Netzwerk verbunden und ausschließlich für den VPN-Betrieb verfügbar ist. Außerdem würde ein separates Gerät zusätzlichen Stromverbrauch und Verwaltungsaufwand verursachen.
