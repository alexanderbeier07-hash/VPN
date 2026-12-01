Ist-Zustand:
Mini-PC mit ProxMox VE:
Auf dem ProxMox befinden sich 4 VM's, wir werden aber nur die VM's 100 (VPN), 101 (NextCloud) und die 102 Uptime Kuma (Monitoring) verwenden
VPN VM (100) ist bereits konfiguriert. Hier befindet sich die Anwendung Tailscale. Wir werden allerdings die Anwendung "WireGuard-PN" installieren und konfigurieren. Eine Gegenüberstellung der VPN-Lösungen wird noch erfolgen.
Die VM (101) mit Nexcloud bzw. dem Fileserver ist auch bereits konfiguriert. Hier befinden sich Datein (Schulmaterial, Private Dokumente etc.) von allen Projektteilnehmern; dies muss in der Schutzbedarfs- und Risikoanalyse beachtet werden.
Die VM (102) mit Uptime Kuma die Monitoring-Lösung ist auch bereits konfiguriert. Hier wird alles überwacht von Smart-Home über die VPN Verbindung bis hin zu Nexcloud und allgemeine Netzwerkverbindungen.


Soll: 

VPN Tunnel mit dem man sich auf dem Heimserver drauf schalten kann.
Auf dem Fileserver liegen Datein die ständig Verfügbar sein müssen weil die Datein benötigt werden um die Arbeitsfähigkeit zu gewährleisten.
Die Monetoring Daten dienen zur Überwachung und gewährleistung der Verfügbarkeit von den einzelnen VMs.
Das Smarthome Control Center dient der bequemen Steuerung von Smarthome funktionen von überall. Außerdem dient es der Verwaltung und überwachung des Hauses und von alles Smarthome Funktionen.
