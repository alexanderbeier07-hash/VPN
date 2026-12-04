# WireGuard über Tailscale zum Proxmox-Netzwerk

> **Projektstatus: teilweise eingerichtet – noch nicht vollständig funktionsfähig**
>
> Ziel ist, dass sich ein Smartphone ausschließlich mit **WireGuard** verbindet. Ein Debian-Client betreibt den WireGuard-Server und nutzt im Hintergrund **Tailscale**, um den Verkehr in Richtung des Proxmox-Netzwerks weiterzuleiten.
>
> **Wichtig:** Die Verbindung zwischen Debian und dem Proxmox-Netzwerk wurde bereits getestet. Die externe Erreichbarkeit des WireGuard-Servers für ein Smartphone außerhalb des Schul-/Heimnetzwerks ist noch nicht gelöst. Ein QR-Code allein würde dieses Erreichbarkeitsproblem nicht beheben.

## 1. Ziel und Aufbau

Geplanter Datenweg:

```text
Smartphone
(WireGuard-Client; kein Tailscale erforderlich)
        |
        | WireGuard, UDP 51820
        v
Debian-Client im Schulnetz
(WireGuard-Server + Tailscale-Client)
        |
        | Tailscale
        v
Bestehender Tailscale-VPN-LXC auf Proxmox
(Subnet-Router für 192.168.178.0/24)
        |
        v
Proxmox-Netzwerk
192.168.178.0/24
```

Die Aufgaben der Komponenten:

- **WireGuard** stellt den VPN-Tunnel zwischen Smartphone und Debian-Client bereit.
- **Tailscale** verbindet den Debian-Client mit dem bestehenden Proxmox-Netzwerk.
- **IP-Forwarding** erlaubt Debian, Pakete zwischen WireGuard und Tailscale weiterzuleiten.
- **NAT/MASQUERADE** sorgt dafür, dass die weitergeleiteten Pakete im Zielnetz über die Tailscale-Adresse des Debian-Clients erscheinen.
- Der bestehende VPN-LXC kündigt das Proxmox-LAN als Tailscale-Subnet-Route an.

## 2. Geräte und bisherige Adressen

| Gerät / Schnittstelle | Adresse | Bedeutung |
|---|---:|---|
| Neuer Debian-Client, WLAN | `192.168.11.127` | Lokale Netzwerkschnittstelle |
| Neuer Debian-Client, Tailscale | `100.118.252.84` | Tailscale-Adresse |
| Bestehender VPN-LXC, LAN | `192.168.178.129` | Gerät im Proxmox-LAN |
| Bestehender VPN-LXC, Tailscale | `100.67.15.88` | Tailscale-Adresse |
| Proxmox-Host | `192.168.178.132` | Weboberfläche normalerweise über TCP 8006 |
| Proxmox-LAN | `192.168.178.0/24` | Subnetz, das über Tailscale erreichbar gemacht wird |
| WireGuard-Servernetz | `10.8.0.0/24` | Geplantes VPN-Netz |
| WireGuard-Serveradresse | `10.8.0.1` | Adresse von `wg0` |
| WireGuard-Port | UDP `51820` | Geplanter Listen-Port |

Adressen können sich ändern. Vor einer erneuten Einrichtung immer mit `ip -br addr`, `ip route` und `tailscale status` prüfen.

## 3. Warum wurde ein separater Debian-Client verwendet?

Der WireGuard-Server wurde bewusst auf einen separaten Debian-Client verlegt und nicht direkt auf dem Proxmox-Host eingerichtet:

1. **Trennung der Rollen:** Proxmox bleibt primär Hypervisor und verwaltet virtuelle Maschinen und Container. Der VPN-Dienst läuft auf einem separaten System.
2. **Weniger Änderungen am Hypervisor:** Installation, Firewall-Regeln und VPN-Konfiguration verändern nicht direkt das Betriebssystem des Proxmox-Hosts.
3. **Unabhängige Wartung:** Debian und WireGuard können separat aktualisiert, neu gestartet und getestet werden.
4. **Dedizierter VPN-Endpunkt:** Der Client kann dauerhaft eingeschaltet und mit dem Netzwerk verbunden bleiben.
5. **Nutzung der bestehenden Tailscale-Verbindung:** Debian kann eine ausgehende Tailscale-Verbindung zum bereits vorhandenen Proxmox-Netz aufbauen. Dadurch muss Debian nicht selbst als zusätzlicher Router am Internetanschluss eingerichtet werden.
6. **Nachvollziehbare Projektarchitektur:** Die Aufgaben sind klar getrennt: Smartphone–Debian über WireGuard und Debian–Proxmox über Tailscale.

**Betriebsvoraussetzung:** Der Debian-Client muss eingeschaltet sein und sowohl eine funktionierende Netzwerkverbindung als auch eine aktive Tailscale-Verbindung haben. WLAN funktioniert, eine stabile kabelgebundene Verbindung ist im Dauerbetrieb meist vorzuziehen.

## 4. Einrichtung des Tailscale-Subnet-Routers

Dieser Abschnitt betrifft den **bestehenden VPN-LXC auf Proxmox**, nicht den neuen Debian-Client.

### 4.1 IP-Forwarding im bestehenden VPN-LXC aktivieren

Als `root` im bestehenden VPN-LXC:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Bedeutung:

- Die erste Zeile legt die IPv4-Weiterleitung dauerhaft über eine Sysctl-Konfigurationsdatei fest.
- Die zweite Zeile lädt die Einstellung sofort.
- Erwarteter Wert: `net.ipv4.ip_forward = 1`.

### 4.2 Proxmox-LAN als Route ankündigen

Im bestehenden VPN-LXC:

```bash
tailscale up --advertise-routes=192.168.178.0/24
```

Damit kündigt der LXC das Netzwerk `192.168.178.0/24` als erreichbare Subnet-Route im Tailscale-Netz an.

### 4.3 Route in der Tailscale-Verwaltung freigeben

In der Tailscale-Admin-Konsole:

1. Den Rechner `vpn` (bestehender VPN-LXC) öffnen.
2. **Edit route settings** auswählen.
3. `192.168.178.0/24` aktivieren.
4. Speichern.

Die Route war im dokumentierten Setup bereits aktiviert.

### 4.4 Debian anweisen, angekündigte Routen zu akzeptieren

Auf dem neuen Debian-Client:

```bash
tailscale up --accept-routes
```

Damit akzeptiert Debian Subnet-Routen, die andere Tailscale-Geräte ankündigen.

### 4.5 Verbindung prüfen

Auf dem neuen Debian-Client:

```bash
tailscale status
tailscale ip -4
ip route
ping -c 4 100.67.15.88
ping -c 4 192.168.178.132
```

Bedeutung:

- `tailscale status`: zeigt Geräte und deren Tailscale-Status.
- `tailscale ip -4`: zeigt die eigene Tailscale-IPv4-Adresse.
- `ip route`: zeigt die lokale Routing-Tabelle.
- Der erste Ping testet den bestehenden VPN-LXC.
- Der zweite Ping testet den Proxmox-Host über die angekündigte Subnet-Route.

Im bisherigen Test antwortete `100.67.15.88` auf den Ping. Nach Aktivierung der Route wurde auch der Zugriff auf das Proxmox-Netzwerk vom Debian-Client aus ermöglicht.

Die Proxmox-Weboberfläche kann anschließend beispielsweise mit `https://192.168.178.132:8006` getestet werden. Ein erfolgreicher Ping allein beweist noch nicht, dass der Webdienst auf TCP-Port 8006 erreichbar ist.

## 5. WireGuard auf dem neuen Debian-Client installieren

Alle folgenden Befehle dieses Abschnitts werden auf dem **neuen Debian-Client** ausgeführt.

### 5.1 Root-Shell öffnen

Falls der angemeldete Benutzer keine `sudo`-Berechtigung hat:

```bash
su -
```

Das Root-Passwort eingeben. Bei der Passworteingabe werden keine Zeichen angezeigt.

### 5.2 System aktualisieren und Pakete installieren

```bash
apt update && apt upgrade -y
apt install curl -y
apt install wireguard wireguard-tools qrencode -y
apt install iptables -y
```

Bedeutung:

- `apt update`: aktualisiert die Paketlisten.
- `apt upgrade -y`: installiert verfügbare Paketaktualisierungen.
- `curl`: wird unter anderem zum Abruf des Tailscale-Installationsskripts verwendet.
- `wireguard` und `wireguard-tools`: WireGuard und Verwaltungswerkzeuge.
- `qrencode`: kann später einen Client-Konfigurations-QR-Code erzeugen.
- `iptables`: stellt die verwendeten Firewall- und NAT-Regeln bereit.

### 5.3 Tailscale auf Debian installieren und anmelden

Im Projekt wurde das offizielle Installationsskript verwendet:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

Den angezeigten Anmeldelink im Browser öffnen und Debian mit dem bestehenden Tailscale-Konto verbinden.

Anschließend prüfen:

```bash
tailscale status
tailscale ip -4
```

### 5.4 IPv4-Forwarding auf Debian aktivieren

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-wireguard.conf
sysctl -p /etc/sysctl.d/99-wireguard.conf
```

Damit darf Debian IPv4-Pakete zwischen seinen Schnittstellen weiterleiten. Die Einstellung wird in einer Datei unter `/etc/sysctl.d/` hinterlegt und sofort geladen.

Kontrolle:

```bash
sysctl net.ipv4.ip_forward
```

Erwartet:

```text
net.ipv4.ip_forward = 1
```

## 6. WireGuard-Schlüssel und Serverkonfiguration

### 6.1 Schlüsselverzeichnis und Schlüssel erzeugen

Auf Debian:

```bash
mkdir -p /etc/wireguard
cd /etc/wireguard
umask 077
wg genkey | tee server_private.key | wg pubkey > server_public.key
```

Bedeutung:

- `mkdir -p`: erstellt das Konfigurationsverzeichnis, falls es noch nicht existiert.
- `umask 077`: sorgt dafür, dass neu erstellte Dateien standardmäßig nur für den Besitzer zugänglich sind.
- `wg genkey`: erzeugt einen privaten WireGuard-Schlüssel.
- `wg pubkey`: leitet daraus den öffentlichen Schlüssel ab.

Den öffentlichen Schlüssel kann man anzeigen:

```bash
cat /etc/wireguard/server_public.key
```

**Sicherheit:** `server_private.key` ist geheim und darf niemals veröffentlicht, in GitHub eingecheckt oder in Screenshots geteilt werden. Nur der öffentliche Schlüssel darf an Peers weitergegeben werden.

Im bisherigen Verlauf wurde ein privater Schlüssel auf einem Screenshot sichtbar. Deshalb wurde ein neues Schlüsselpaar erstellt und der private Schlüssel in der Konfiguration ersetzt. Falls ein Schlüssel offengelegt wurde, darf das alte Schlüsselpaar nicht weiterverwendet werden.

### 6.2 Serverkonfiguration erstellen

Datei öffnen:

```bash
nano /etc/wireguard/wg0.conf
```

Bisherige Grundkonfiguration:

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = HIER_DEN_INHALT_VON_server_private.key_EINTRAGEN
```

Den Platzhalter durch den Inhalt der privaten Schlüsseldatei ersetzen. Den Schlüssel nicht in GitHub oder in eine Dokumentation übernehmen.

Datei speichern: `Strg + O`, Enter, anschließend `Strg + X`.

Berechtigungen absichern:

```bash
chmod 600 /etc/wireguard/server_private.key /etc/wireguard/wg0.conf
```

`chmod 600` beschränkt den Zugriff auf Besitzer-Lesen und Besitzer-Schreiben.

### 6.3 Weiterleitung zwischen WireGuard und Tailscale

In `/etc/wireguard/wg0.conf` wurden zusätzlich diese Zeilen ergänzt:

```ini
PostUp = iptables -A FORWARD -i %i -o tailscale0 -j ACCEPT; iptables -A FORWARD -i tailscale0 -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o tailscale0 -j MASQUERADE

PostDown = iptables -D FORWARD -i %i -o tailscale0 -j ACCEPT; iptables -D FORWARD -i tailscale0 -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -D POSTROUTING -s 10.8.0.0/24 -o tailscale0 -j MASQUERADE
```

Erklärung:

- `PostUp`: führt Regeln aus, nachdem `wg0` gestartet wurde.
- `PostDown`: entfernt diese Regeln beim Stoppen von `wg0`.
- `FORWARD`: erlaubt die Weiterleitung vom WireGuard-Interface (`%i`, hier `wg0`) zur Tailscale-Schnittstelle.
- `RELATED,ESTABLISHED`: erlaubt Rückverkehr zu bereits aufgebauten Verbindungen.
- `MASQUERADE`: ersetzt die Quelladresse des WireGuard-Clients beim Verlassen über `tailscale0` durch die passende Adresse des Debian-Clients.

Diese Regeln setzen voraus, dass `tailscale0` vorhanden ist und die Route zum Zielnetz über Tailscale funktioniert. Sie ersetzen nicht die erforderliche Erreichbarkeit des WireGuard-Listen-Ports von außen.

## 7. WireGuard starten und Status kontrollieren

```bash
wg-quick up wg0
wg show
```

Bedeutung:

- `wg-quick up wg0`: richtet das Interface `wg0` anhand von `/etc/wireguard/wg0.conf` ein.
- `wg show`: zeigt den Laufzeitstatus, den Listen-Port und eingetragene Peers.

Im bisherigen Test wurde `wg0` erfolgreich gestartet. Angezeigt wurden die Adresse `10.8.0.1/24` und UDP-Port `51820`.

**Wichtig:** In der bisherigen `wg show`-Ausgabe war noch kein Peer eingetragen. Das Smartphone war daher noch nicht als WireGuard-Peer eingerichtet und es gab noch keinen Smartphone-Handshake.

Zum späteren automatischen Start beim Booten:

```bash
systemctl enable wg-quick@wg0
```

Zum Stoppen:

```bash
wg-quick down wg0
```

## 8. Was noch fehlt

Die folgenden Punkte sind **noch nicht abgeschlossen**:

1. **Smartphone-Peer hinzufügen:** Auf dem Smartphone muss ein WireGuard-Schlüsselpaar erzeugt werden. Der öffentliche Schlüssel des Smartphones wird in `wg0.conf` unter einem `[Peer]`-Abschnitt eingetragen. Der private Schlüssel bleibt auf dem Smartphone.
2. **Client-Konfiguration erstellen:** Die iPhone-Konfiguration benötigt unter anderem die Client-Adresse `10.8.0.2/32`, den öffentlichen Server-Schlüssel und einen passenden `Endpoint`.
3. **QR-Code erzeugen:** Erst wenn die vollständige Client-Konfiguration korrekt ist, kann daraus ein QR-Code erzeugt werden. Der QR-Code enthält vertrauliche Client-Konfigurationsdaten und darf nicht öffentlich geteilt oder in GitHub gespeichert werden.
4. **Erreichbarkeit von außen lösen:** Der WireGuard-Server muss vom iPhone über UDP-Port `51820` erreichbar sein. Eine Tailscale-Verbindung vom Debian-Client zum Proxmox-Netzwerk macht den WireGuard-Port nicht automatisch aus dem Internet erreichbar.
5. **Firewall und Routing testen:** Nach Herstellung eines Handshakes müssen Zugriff auf den Proxmox-Host und auf die gewünschten Dienste getestet werden.

### Warum die externe Erreichbarkeit noch ein Problem ist

Der Debian-Client befindet sich hinter dem Netzwerk, in dem er installiert wurde. Eine private WLAN-Adresse wie `192.168.11.127` ist aus dem Internet nicht direkt erreichbar. Ohne Portweiterleitung am Router, eine geeignete öffentliche IPv6-Erreichbarkeit mit passender Firewall oder einen öffentlich erreichbaren Vermittlungspunkt kann das iPhone den WireGuard-Server von außerhalb nicht einfach initiieren.

Tailscale kann selbst Verbindungen über NAT-Traversal und gegebenenfalls Relays herstellen. Diese Fähigkeit gilt aber für Tailscale-Teilnehmer. Ein iPhone, auf dem ausschließlich die normale WireGuard-App läuft, kann nicht automatisch die Tailscale-Verbindung des Debian-Clients als Transportweg verwenden.

**Daher ist die Architektur bis zur Weiterleitung vom Debian-Client ins Proxmox-Netz vorbereitet, aber der reine WireGuard-Zugriff von einem externen iPhone ist noch nicht nachgewiesen.** Keine erfolgreiche Verbindung von außen behaupten, bevor ein echter Handshake getestet wurde.

## 9. Nützliche Diagnosebefehle

```bash
ip -br addr
```
Zeigt Netzwerkschnittstellen und IP-Adressen.

```bash
ip route
```
Zeigt die Routing-Tabelle.

```bash
tailscale status
```
Zeigt Tailscale-Geräte und Verbindungsstatus.

```bash
tailscale netcheck
```
Prüft die Netzwerkbedingungen für Tailscale-Verbindungen.

```bash
wg show
```
Zeigt WireGuard-Status und Peers.

```bash
systemctl status wg-quick@wg0
```
Zeigt den Status des WireGuard-Systemdienstes.

```bash
journalctl -u wg-quick@wg0 --no-pager -n 50
```
Zeigt die letzten Protokollmeldungen des WireGuard-Dienstes.

```bash
curl -k -I https://192.168.178.132:8006
```
Testet die HTTPS-Erreichbarkeit der Proxmox-Weboberfläche. `-k` überspringt die Zertifikatsprüfung und sollte nur für diesen gezielten Test verwendet werden.

## 10. Sicherheit und GitHub

- Niemals private WireGuard-Schlüssel, vollständige Client-Konfigurationen oder QR-Codes in ein öffentliches Repository hochladen.
- Keine Passwörter, Tokens oder sonstige Zugangsdaten dokumentieren.
- In einer öffentlichen Dokumentation nur Beispielwerte oder Platzhalter verwenden.
- `wg0.conf` enthält den privaten Server-Schlüssel und gehört nicht in Git.
- Falls versehentlich ein privater Schlüssel veröffentlicht wurde: neues Schlüsselpaar erstellen und alle betroffenen Peer-Konfigurationen aktualisieren.
- Firewall-Regeln und Routen nur gezielt ändern und vor Änderungen den aktuellen Zustand dokumentieren.

Empfohlene `.gitignore`-Einträge:

```gitignore
# WireGuard secrets and live configuration
/etc/wireguard/
*.key
*.conf
```

Hinweis: `.gitignore`-Muster beziehen sich auf Pfade innerhalb des Git-Repositories. Besser ist es, echte WireGuard-Konfigurationsdateien grundsätzlich gar nicht in das Repository zu kopieren. Die Dokumentation selbst enthält bewusst keine privaten Schlüssel.

---

## Kurzfazit

Der separate Debian-Client wurde als WireGuard-Server gewählt, damit der Proxmox-Host selbst möglichst unverändert bleibt. Der bestehende VPN-LXC stellt über Tailscale die Route in das Proxmox-Netz `192.168.178.0/24` bereit. Der neue Debian-Client akzeptiert diese Route und soll WireGuard-Verkehr über `tailscale0` weiterleiten.

Die Tailscale-Verbindung und die Erreichbarkeit des Proxmox-Netzes vom Debian-Client wurden im Verlauf eingerichtet und getestet. WireGuard wurde installiert, mit `wg0` konfiguriert und gestartet. Ein Smartphone-Peer sowie ein erfolgreicher externer WireGuard-Verbindungsaufbau fehlen noch. Insbesondere muss die Erreichbarkeit des WireGuard-Servers von außerhalb des Schul-/Heimnetzes geklärt werden.
