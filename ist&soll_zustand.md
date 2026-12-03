# Ist-Zustand

Der Mini-PC fungiert als Basis für die virtuelle Infrastruktur und wird mit Proxmox VE betrieben. Auf dem System sind insgesamt vier virtuelle Maschinen eingerichtet, von denen drei für das Projekt genutzt werden:

- **VM 104 – VPN:** Die virtuelle Maschine ist bereits eingerichtet und verwendet aktuell Tailscale. Im Rahmen des Projekts soll die bestehende Lösung durch WireGuard ersetzt und anschließend vollständig konfiguriert werden.
- **VM 101 – Nextcloud bzw. Fileserver:** Diese Maschine ist ebenfalls bereits eingerichtet. Auf ihr werden Dateien der Projektteilnehmer gespeichert, darunter Schulmaterialien sowie private Dokumente. Aufgrund der sensiblen Inhalte sind Datenschutz und IT-Sicherheit besonders wichtig.
- **VM 102 – Uptime Kuma:** Die virtuellen Maschinen und weitere Dienste werden mit Uptime Kuma überwacht. Dabei umfasst die Kontrolle unter anderem die VPN-Verbindung, den Nextcloud-Fileserver sowie weitere Netzwerkverbindungen. Besonders relevante Bereiche sind die Smart-Home-Anwendungen und die interne Kommunikation.

# Soll-Zustand

Die Umgebung soll einen sicheren und zuverlässigen Zugriff auf den Heimserver ermöglichen. Dafür wird ein VPN-Tunnel eingerichtet, über den sich berechtigte Personen von extern mit dem Heimnetzwerk verbinden können.

Auf dem Fileserver sollen Dateien dauerhaft und unterbrechungsfrei verfügbar sein. Dadurch wird sichergestellt, dass benötigte Arbeitsmaterialien jederzeit zugänglich sind und die Arbeitsfähigkeit der Projektteilnehmer nicht eingeschränkt wird.

Die Monitoring-Daten sollen einen Überblick über die Verfügbarkeit und den Zustand der einzelnen virtuellen Maschinen liefern. Mithilfe von Uptime Kuma können Ausfälle oder Verbindungsprobleme frühzeitig erkannt und behoben werden.

Das Smart-Home-Control-Center soll die Verwaltung und Steuerung der Smart-Home-Funktionen erleichtern. Über eine sichere Verbindung soll es möglich sein, Geräte und Systeme von überall aus zu steuern und den Zustand des Hauses zu überwachen.
