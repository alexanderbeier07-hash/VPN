
| Gefährdung | Häufigkeit | Auswirkung | Risiko | Behandlung |
|---|---|---|---|---|
|  G0.8 Ausfall oder Störung der Stromversorgung  |selten |beträchtlich |mittel |Regelmäßige Datensicherungen und automatischer Neustart der VPN-VM nach einem Host-Neustart|
|  G0.9 Ausfall oder Störung von Kommunikationsnetzten  |mittel | beträchtlich |mittel |	Netzwerkverbindung überwachen und Internetverbindung regelmäßig überprüfen|
|  G0.11 Ausfall oder Störung von Dienstliestungsunternehmen  |mittel |beträchtlich |mittel |Abhängigkeiten von Internetanbieter und Hosting-Diensten dokumentieren |
|  G0.16 Diebstahl von Geräten, Dateiträgern oder Dokumenten  |selten |exsistenzbedrohend |mittel |Geräte physisch sichern und Festplattenverschlüsselung einsetzen, wo sinnvoll |
|  G0.17 Verlust von Geräten, Dateiträgern oder Dokumenten  |selten |exsistenzbedrohend |mittel |VPN-Schlüssel sicher aufbewahren und verlorene Zugänge sofort sperren |
|  G0.19 Offenlegung schützenwerter Informationen  |mittel  |exsistenzbedrohend |**hoch** |WireGuard-Verschlüsselung, sichere Schlüsselverwaltung und restriktive Firewall-Regeln |
|  G0.21 Manipulation von Hard- oder Software  |selten |beträchtlich |mittel |Nur vertrauenswürdige Softwarequellen verwenden und Updates installieren|
|  G0.22 Manipulation von Informationen  |selten |beträchtlich |mittel |Konfigurationsdateien schützen und Änderungen dokumentieren|
|  G0.23 Unbefugtes eindringen in IT-Systeme  |mittel | exsistenzbedrohend|**hoch** |Firewall, individuelle WireGuard-Schlüssel und Zugriffsbeschränkungen einsetzen|
|  G0.24 Zerstören von Geräten oder Dateiträgern  |selten |beträchtlich |mittel |	Regelmäßige Backups und Wiederherstellungsmöglichkeiten vorsehen|
|  G0.25 Ausfall von Geräten oder Dateiträgern |mittel|begrentzt |gering |VPN-VM regelmäßig sichern und Wiederherstellung auf dem Proxmox-Host testen|
|  G0.26 Fehlfunktion von Geräten oder Dateiträgern |mittel |begrentzt |gering |Systemüberwachung und regelmäßige Funktionstests durchführen|
|  G0.30 Unberechtigte nutzung oder Administration von Geräten und Systemen |mittel |beträchtlich |**hoch** |Individuelle VPN-Zugänge und Schlüssel verwenden; nicht benötigte Zugänge sperren|
|  G0.31 Fehlerhafte Nutzung von Geräten oder Systemen   |häufig|begrentzt |gering |Dokumentation und klare Installationsanleitungen für Benutzer erstellen|  
|  G0.32 Missbrauch von Berechtigungen   |mittel | beträchtlich |**hoch** |Berechtigungen nach dem Minimalprinzip vergeben und regelmäßig überprüfen| 
|  G0.40 Verhinderung von Diensten(Denial of Service)  |selten|begrentzt* |gering |Firewall-Regeln, Überwachung und Begrenzung unnötiger Netzwerkzugriffe| 
|  G0.43 einspielen von Nachrichten    |selten|beträchtlich |mittel |WireGuard-Protokoll verwenden und aktuelle Softwareversionen einsetzen  | 
|  G0.44 Unbefugtes eindringen in Räumlichkeiten   |selten|exsistenzbedrohend |mittel |Proxmox-Host und Datenträger vor unbefugtem physischem Zugriff schützen| 
|  G0.45 Datenverlust   |selten|begrentzt |gering |Regelmäßige Backups der VM und der WireGuard-Konfiguration erstellen| 
|  G0.46 Integritätsverlust schützenswerter Informationen  |selten|exsistenzbedrohend |mittel |	Konfigurationen gegen unbefugte Änderungen schützen und Änderungen protokollieren| 

begrenzt*= Bei Smarthome, wenn elektronische Schlösser nicht mehr funktionieren
