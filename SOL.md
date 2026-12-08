
# WireGuard-Zugang zum Proxmox-Netzwerk über Tailscale

> **Projektstatus: erfolgreich eingerichtet und getestet**
>
> Das iPhone verbindet sich ausschließlich mit der WireGuard-App. Auf dem Debian-Client läuft der WireGuard-Server. Dieser leitet den Verkehr über seine bestehende Tailscale-Verbindung in das Proxmox-Netzwerk weiter.
>
> Die Verbindungskette wurde nach Angaben des Projektteams am 03.12.2026 vollständig eingerichtet und getestet.

## 1. Ziel und Netzwerkarchitektur

Das Ziel ist ein sicherer Fernzugriff vom iPhone auf ausgewählte Systeme im Proxmox-Netzwerk. Auf dem iPhone wird dafür nur WireGuard benötigt. Tailscale wird im Hintergrund auf dem Debian-Client und auf dem bestehenden Proxmox-VPN-LXC verwendet.

```text
iPhone
WireGuard-App
    |
    | WireGuard-Tunnel (UDP 51820)
    v
Debian-Client im Schulnetz
WireGuard-Server + Tailscale-Client
    |
    | Tailscale-Verbindung
    v
Bestehender VPN-LXC auf Proxmox
Tailscale-Subnet-Router
    |
    | Route: 192.168.178.0/24
    v
Proxmox-Netzwerk
z. B. Proxmox-Host: 192.168.178.132
```

### Aufgaben der Komponenten

| Komponente | Aufgabe |
|---|---|
| iPhone / WireGuard | Baut den verschlüsselten VPN-Tunnel zum Debian-Server auf. |
| Debian-Client | Nimmt die WireGuard-Verbindung an und leitet den Verkehr über Tailscale weiter. |
| Tailscale | Verbindet den Debian-Client mit dem bestehenden VPN-Netz. |
| VPN-LXC auf Proxmox | Kündigt das Proxmox-LAN als Tailscale-Subnet-Route an. |
| Proxmox-LAN | Enthält den Proxmox-Host und weitere interne Systeme. |

**Wichtig:** Das iPhone benötigt keine Tailscale-App. Die Tailscale-Verbindung wird ausschließlich auf den beteiligten Servern bzw. Clients für den Transport in das Proxmox-Netz verwendet.

## 2. Geräte und Adressen

Die folgende Tabelle hält die im Projekt dokumentierten Adressen fest. Dynamische Adressen können sich ändern und sollten bei Änderungen mit `ip -br addr`, `ip route` und `tailscale status` überprüft werden.

| Gerät / Schnittstelle | Adresse | Bedeutung |
|---|---:|---|
| Debian-Client, WLAN | `192.168.11.127` | Lokale Netzwerkschnittstelle |
| Debian-Client, Tailscale | `100.118.252.84` | Tailscale-Adresse |
| Bestehender VPN-LXC, LAN | `192.168.178.129` | Gerät im Proxmox-LAN |
| Bestehender VPN-LXC, Tailscale | `100.67.15.88` | Tailscale-Adresse |
| Proxmox-Host | `192.168.178.132` | Proxmox-Weboberfläche über TCP 8006 |
| Proxmox-LAN | `192.168.178.0/24` | Über Tailscale erreichbares Subnetz |
| WireGuard-Netz | `10.8.0.0/24` | VPN-Adressbereich |
| WireGuard-Server (`wg0`) | `10.8.0.1` | Tunneladresse des Debian-Servers |
| WireGuard-Port | UDP `51820` | Listen-Port des Servers |

Die konkrete öffentliche bzw. von außen erreichbare WireGuard-Endpunktadresse und die aktuell verwendeten Peer-Schlüssel gehören in die private Serverkonfiguration, nicht in dieses Repository.

## 3. Warum wurde ein separater Debian-Client verwendet?

Der WireGuard-Server läuft auf einem separaten Debian-Client und nicht direkt auf dem Proxmox-Host.

1. **Trennung der Rollen:** Proxmox bleibt primär für die Virtualisierung zuständig. Der VPN-Dienst wird auf einem eigenständigen System betrieben.
2. **Weniger Eingriffe am Hypervisor:** Installation, Firewall-Regeln und VPN-Konfiguration verändern das Proxmox-Hostsystem nicht direkt.
3. **Unabhängige Wartung:** Debian und WireGuard können separat aktualisiert, neugestartet und gewartet werden.
4. **Dedizierter VPN-Endpunkt:** Der Debian-Client kann dauerhaft eingeschaltet und mit dem Netzwerk verbunden bleiben.
5. **Nutzung der bestehenden Tailscale-Verbindung:** Debian erreicht das Proxmox-Netz über die bereits vorhandene Tailscale-Infrastruktur.
6. **Klare Aufgabenverteilung:** WireGuard stellt den Zugang für das iPhone bereit; Tailscale verbindet die beteiligten Systeme im Hintergrund.

**Betriebsvoraussetzung:** Der Debian-Client muss eingeschaltet sein. Sowohl die WireGuard- als auch die Tailscale-Verbindung müssen aktiv sein. Für den Dauerbetrieb ist eine stabile kabelgebundene Netzwerkverbindung empfehlenswert.

## 4. Tailscale: Proxmox-Netzwerk erreichbar machen

Dieser Teil wird auf dem bestehenden VPN-LXC auf Proxmox und dem neuen Debian-Client eingerichtet.

### 4.1 IPv4-Forwarding auf dem VPN-LXC aktivieren

Als `root` im bestehenden VPN-LXC:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Damit wird die IPv4-Paketweiterleitung dauerhaft aktiviert und direkt geladen.

Kontrolle:

```bash
sysctl net.ipv4.ip_forward
```

Erwarteter Wert:

```text
net.ipv4.ip_forward = 1
```

### 4.2 Proxmox-LAN als Subnet-Route ankündigen

Im bestehenden VPN-LXC:

```bash
tailscale up --advertise-routes=192.168.178.0/24
```

Dadurch kündigt der VPN-LXC das Netzwerk `192.168.178.0/24` als erreichbare Route im Tailscale-Netz an.

### 4.3 Route in der Tailscale-Verwaltung freigeben

In der Tailscale-Admin-Konsole wurde beim Gerät `vpn` (bestehender VPN-LXC) die Route `192.168.178.0/24` unter **Edit route settings** freigegeben.

### 4.4 Debian-Client: Routen akzeptieren

Auf dem Debian-Client:

```bash
tailscale up --accept-routes
```

Damit übernimmt Debian die von anderen Tailscale-Geräten angekündigten Subnet-Routen.

### 4.5 Verbindung überprüfen

Auf Debian:

```bash
tailscale status
tailscale ip -4
ip route
ping -c 4 100.67.15.88
ping -c 4 192.168.178.132
```

Die Befehle zeigen den Tailscale-Status, die eigene Tailscale-Adresse, die Routing-Tabelle und testen die Erreichbarkeit des VPN-LXC sowie des Proxmox-Hosts.

Im Projekt wurde die Verbindung vom Debian-Client in das Proxmox-Netz erfolgreich hergestellt.

## 5. WireGuard auf Debian installieren

Alle Befehle dieses Abschnitts werden auf dem Debian-Client ausgeführt.

### 5.1 Root-Shell öffnen und System aktualisieren

```bash
su -
apt update && apt upgrade -y
```

### 5.2 Benötigte Pakete installieren

```bash
apt install curl -y
apt install wireguard wireguard-tools qrencode -y
apt install iptables -y
```

| Paket | Zweck |
|---|---|
| `wireguard` | WireGuard-VPN |
| `wireguard-tools` | Verwaltungsbefehle wie `wg` und `wg-quick` |
| `qrencode` | Erzeugt QR-Codes aus einer Client-Konfiguration |
| `iptables` | Firewall- und NAT-Regeln |
| `curl` | Abruf des Tailscale-Installationsskripts |

### 5.3 Tailscale installieren und anmelden

Im Projekt wurde das Installationsskript verwendet:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

Anschließend wurde Debian über den angezeigten Anmeldelink mit dem Tailscale-Konto verbunden.

Status prüfen:

```bash
tailscale status
tailscale ip -4
```

### 5.4 IPv4-Forwarding auf Debian aktivieren

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-wireguard.conf
sysctl -p /etc/sysctl.d/99-wireguard.conf
```

Kontrolle:

```bash
sysctl net.ipv4.ip_forward
```

Erwartet:

```text
net.ipv4.ip_forward = 1
```

Die Einstellung erlaubt Debian, IPv4-Pakete zwischen WireGuard und Tailscale weiterzuleiten.

## 6. WireGuard-Schlüssel und Serverkonfiguration

### 6.1 Schlüsselverzeichnis anlegen und Schlüssel erzeugen

Auf Debian:

```bash
mkdir -p /etc/wireguard
cd /etc/wireguard
umask 077
wg genkey | tee server_private.key | wg pubkey > server_public.key
```

- `wg genkey` erzeugt den privaten Schlüssel.
- `wg pubkey` leitet daraus den öffentlichen Schlüssel ab.
- `umask 077` beschränkt die Zugriffsrechte neu erstellter Dateien.

Den öffentlichen Schlüssel kann man anzeigen:

```bash
cat /etc/wireguard/server_public.key
```

**Sicherheit:** Der Inhalt von `server_private.key` ist geheim. Er darf weder in GitHub noch in Screenshots oder öffentlichen Dokumentationen auftauchen. Im Verlauf der Einrichtung wurde ein offengelegter Schlüssel ersetzt und ein neues Schlüsselpaar erstellt.

### 6.2 Serverkonfiguration bearbeiten

```bash
nano /etc/wireguard/wg0.conf
```

Grundkonfiguration des Servers:

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <PRIVATER_SERVER_SCHLUESSEL>
```

Der Platzhalter steht hier nur zur Veranschaulichung. In der tatsächlichen Datei muss der private Schlüssel eingetragen sein. Er darf nicht in GitHub übernommen werden.

### 6.3 Weiterleitung zwischen WireGuard und Tailscale einrichten

In derselben Datei `/etc/wireguard/wg0.conf` wurden folgende Regeln ergänzt:

```ini
PostUp = iptables -A FORWARD -i %i -o tailscale0 -j ACCEPT; iptables -A FORWARD -i tailscale0 -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o tailscale0 -j MASQUERADE

PostDown = iptables -D FORWARD -i %i -o tailscale0 -j ACCEPT; iptables -D FORWARD -i tailscale0 -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -D POSTROUTING -s 10.8.0.0/24 -o tailscale0 -j MASQUERADE
```

**Erklärung:**

- `PostUp` führt die Regeln beim Start von `wg0` aus.
- `PostDown` entfernt die Regeln beim Stoppen von `wg0`.
- `FORWARD` erlaubt die Weiterleitung vom WireGuard-Interface zur Tailscale-Schnittstelle.
- `RELATED,ESTABLISHED` erlaubt den zu einer bestehenden Verbindung gehörenden Rückverkehr.
- `MASQUERADE` passt die Quelladresse beim Verlassen über `tailscale0` an.

Die Regeln verbinden damit den WireGuard-Adressbereich `10.8.0.0/24` mit dem Tailscale-Weg zum Proxmox-Netz.

### 6.4 Dateirechte absichern

```bash
chmod 600 /etc/wireguard/server_private.key /etc/wireguard/wg0.conf
```

Damit sind die Dateien nur für `root` les- und schreibbar.

## 7. WireGuard starten und automatisch starten lassen

WireGuard starten:

```bash
wg-quick up wg0
```

Status anzeigen:

```bash
wg show
```

Der Status zeigt unter anderem das Interface, den Listen-Port und die eingerichteten Peers.

WireGuard für den automatischen Start beim Systemstart aktivieren:

```bash
systemctl enable wg-quick@wg0
```

WireGuard manuell stoppen:

```bash
wg-quick down wg0
```

## 8. iPhone als WireGuard-Client

Das iPhone verwendet die offizielle WireGuard-App. Es wird **kein Tailscale auf dem iPhone benötigt**.

Für eine Client-Konfiguration werden grundsätzlich benötigt:

- ein eigenes Schlüsselpaar für das iPhone,
- eine eindeutige Tunnel-IP aus dem WireGuard-Netz,
- der öffentliche Schlüssel des Debian-Servers,
- die erreichbare Serveradresse und der WireGuard-Port,
- die gewünschten Zielnetze, die durch den Tunnel laufen sollen.

Die konkreten privaten Schlüssel und die vollständige iPhone-Konfiguration werden bewusst nicht in dieser Dokumentation gespeichert. Sie gehören ausschließlich auf die jeweiligen Geräte.

Ein QR-Code kann die Client-Konfiguration bequem in die WireGuard-App übertragen. Der QR-Code enthält jedoch vertrauliche VPN-Zugangsdaten und darf deshalb nicht öffentlich geteilt oder in GitHub hochgeladen werden.

## 9. Funktionstest und Fehlerdiagnose

Nach dem Verbinden des iPhones sollte der Status auf Debian kontrolliert werden:

```bash
wg show
```

Wichtige Informationen:

- **Peer:** zeigt den eingetragenen iPhone-Client.
- **latest handshake:** zeigt, wann zuletzt ein erfolgreicher Handshake stattgefunden hat.
- **transfer:** zeigt gesendete und empfangene Datenmengen.

Weitere Diagnosebefehle:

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
Zeigt den Status der Tailscale-Geräte.

```bash
systemctl status wg-quick@wg0
```
Zeigt den Status des WireGuard-Dienstes.

```bash
journalctl -u wg-quick@wg0 --no-pager -n 50
```
Zeigt die letzten Protokollmeldungen des WireGuard-Dienstes.

```bash
curl -k -I https://192.168.178.132:8006
```
Testet vom Debian-Client aus die HTTPS-Erreichbarkeit der Proxmox-Weboberfläche. `-k` überspringt die Zertifikatsprüfung und ist nur für einen gezielten Test gedacht.

## 10. Sicherheitsmaßnahmen und GitHub

- Private WireGuard-Schlüssel niemals veröffentlichen.
- Keine vollständigen Client-Konfigurationen oder QR-Codes in ein öffentliches Repository hochladen.
- Keine Passwörter, Tokens oder sonstige Zugangsdaten dokumentieren.
- `wg0.conf` enthält den privaten Server-Schlüssel und gehört nicht in Git.
- Falls ein privater Schlüssel offengelegt wurde, muss ein neues Schlüsselpaar erstellt und die zugehörige Peer-Konfiguration aktualisiert werden.
- Firewall-Regeln und Routen gezielt setzen und Änderungen dokumentieren.
- Den Debian-Client aktuell halten und nur benötigte Dienste bzw. Ports freigeben.
- Den Zugriff auf interne Systeme auf die tatsächlich benötigten Zielnetze und Dienste beschränken.

Empfohlene `.gitignore`-Einträge:

```gitignore
# WireGuard-Schlüssel und echte Konfigurationen nicht versionieren
*.key
wg0.conf
```

Die `.gitignore` ist nur eine zusätzliche Schutzmaßnahme. Echte Schlüssel und Konfigurationen sollten grundsätzlich gar nicht erst in das Repository kopiert werden.

## 11. Lessons Learned – Unterrichtsmaterial und Empfehlungen

Dieses Kapitel fasst die Erfahrungen aus dem Projekt so zusammen, dass nachfolgende Schüler den Aufbau nachvollziehen und als Anleitung für ein eigenes VPN-Projekt nutzen können.

### 11.1 Projektmotivation: Warum WireGuard und Tailscale kombinieren?

Am Anfang steht die Frage: Warum wurde nicht einfach nur WireGuard oder nur Tailscale verwendet?

Die beiden Lösungen übernehmen in unserem Aufbau unterschiedliche Aufgaben:

| Lösung | Aufgabe in unserem Projekt |
|---|---|
| WireGuard | Stellt den direkten VPN-Zugang vom iPhone zum Debian-Client her. |
| Tailscale | Verbindet den Debian-Client mit dem bestehenden VPN-Netz und macht das Proxmox-LAN über eine Subnet-Route erreichbar. |

WireGuard ist das VPN-Protokoll, das wir für den Zugang vom mobilen Endgerät verwenden. Tailscale baut ein verwaltetes Netzwerk zwischen den angemeldeten Geräten auf und verwendet WireGuard-Technologie für die verschlüsselte Kommunikation. Es bietet zusätzlich Funktionen wie Geräteverwaltung und das Verteilen von Routen.

**Warum die Kombination sinnvoll war:**

- Das iPhone sollte ausschließlich die WireGuard-App benötigen.
- Das Proxmox-Netz war bereits über Tailscale erreichbar.
- Wir konnten den vorhandenen Tailscale-Aufbau weiterverwenden, statt ihn durch eine komplett neue Standortverbindung zu ersetzen.
- Der Debian-Client übernimmt die Verbindung beider Netze und bleibt vom Proxmox-Hypervisor getrennt.

Die beiden VPNs werden nicht automatisch miteinander verbunden. Die Verbindung entsteht durch die Routing-, Forwarding- und NAT-Konfiguration auf dem Debian-Client.

### 11.2 Der Datenweg verständlich erklärt

1. Das iPhone baut einen WireGuard-Tunnel zum Debian-Client auf.
2. Debian nimmt das Paket entgegen und entschlüsselt den WireGuard-Tunnel.
3. Die Routing- und Firewall-Regeln auf Debian leiten das Paket über `tailscale0` weiter. Die NAT-Regel passt dabei die Quelladresse an.
4. Tailscale transportiert das Paket zum VPN-LXC (CT 100) auf Proxmox.
5. Der VPN-LXC stellt die freigegebene Route `192.168.178.0/24` bereit und leitet das Paket in das Proxmox-LAN.
6. Die Antwort läuft über den Rückweg wieder zum Debian-Client und von dort durch den WireGuard-Tunnel zurück zum iPhone.

```text
iPhone
  │  WireGuard-Tunnel
  ▼
Debian-Client
  │  Routing + Firewall + NAT
  │  Tailscale-Verbindung über tailscale0
  ▼
VPN-LXC (CT 100)
  │  Subnet-Route 192.168.178.0/24
  ▼
Proxmox-LAN / Zielsystem
```

**Merksatz für den Unterricht:** WireGuard bringt das Handy bis zum Debian-Client. Tailscale bringt den Debian-Client weiter in das Proxmox-Netz. Routing und NAT auf Debian verbinden die beiden Tunnelstrecken.

### 11.3 Empfehlung: WireGuard-Server auf Debian aufsetzen

Für ein eigenes Schulprojekt empfiehlt sich diese Reihenfolge. Erst sollte die Netzplanung abgeschlossen sein, danach wird installiert und schrittweise getestet.

**Schritt 1 – Netzwerk planen**

Vor der Installation festlegen:

- Welche IP-Adresse bekommt der WireGuard-Server im Tunnel?
- Welchen IP-Bereich erhalten die VPN-Clients?
- Welche internen Netze sollen erreichbar sein?
- Über welche von außen erreichbare Adresse und welchen UDP-Port wird der Server angesprochen?
- Sind Firewall und Router so konfiguriert, dass der benötigte Zugriff möglich ist?
- Überschneiden sich das WireGuard-Netz und die vorhandenen LAN-Netze nicht?

Im Projekt wurden `10.8.0.0/24` als WireGuard-Netz und `10.8.0.1` als Tunneladresse des Debian-Servers verwendet. Das interne Proxmox-Netz ist `192.168.178.0/24`.

**Schritt 2 – Pakete installieren**

Auf Debian als `root`:

```bash
apt update
apt install wireguard wireguard-tools qrencode iptables -y
```

- `wireguard` und `wireguard-tools` stellen VPN und Verwaltungsbefehle bereit.
- `qrencode` kann eine Client-Konfiguration als QR-Code ausgeben.
- `iptables` wird in unserem Aufbau für Weiterleitungs- und NAT-Regeln verwendet.

**Schritt 3 – Schlüssel erzeugen**

```bash
install -d -m 700 /etc/wireguard
cd /etc/wireguard
umask 077
wg genkey | tee server_private.key | wg pubkey > server_public.key
```

Jeder Client benötigt ebenfalls ein eigenes Schlüsselpaar. Der private Schlüssel bleibt immer auf dem jeweiligen Gerät. Auf dem Server wird für einen Client dessen öffentlicher Schlüssel als Peer eingetragen.

**Schritt 4 – IPv4-Weiterleitung aktivieren**

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-wireguard.conf
sysctl -p /etc/sysctl.d/99-wireguard.conf
```

Kontrolle:

```bash
sysctl net.ipv4.ip_forward
```

Der Wert muss `1` sein, damit Debian Pakete zwischen WireGuard und Tailscale weiterleiten darf.

**Schritt 5 – Serverkonfiguration erstellen**

Datei öffnen:

```bash
nano /etc/wireguard/wg0.conf
```

Beispiel für eine Grundkonfiguration. Platzhalter müssen durch die eigenen Werte ersetzt werden:

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <PRIVATER_SERVER_SCHLUESSEL>

[Peer]
PublicKey = <OEFFENTLICHER_SCHLUESSEL_DES_HANDYS>
AllowedIPs = 10.8.0.2/32
```

In unserem Projekt wurden zusätzlich `PostUp`- und `PostDown`-Regeln eingetragen, damit Pakete aus dem WireGuard-Netz über die Tailscale-Schnittstelle weitergeleitet werden. Die konkret eingesetzten Regeln stehen in Kapitel 6.3.

**Schritt 6 – Client konfigurieren**

Beispiel für eine WireGuard-Konfiguration auf einem mobilen Client:

```ini
[Interface]
PrivateKey = <PRIVATER_CLIENT_SCHLUESSEL>
Address = 10.8.0.2/32

[Peer]
PublicKey = <OEFFENTLICHER_SERVER_SCHLUESSEL>
Endpoint = <ERREICHBARE_SERVER_ADRESSE>:51820
AllowedIPs = 10.8.0.0/24, 192.168.178.0/24
PersistentKeepalive = 25
```

`AllowedIPs` legt fest, welche Zielnetze durch den Tunnel geroutet werden. Im Beispiel wird nur das WireGuard-Netz und das Proxmox-LAN über den Tunnel geschickt. Für einen vollständigen Internet-Tunnel wäre eine andere Routen-Konfiguration erforderlich.

Die tatsächliche Serveradresse, Schlüssel und Client-Dateien dürfen nicht in ein öffentliches Repository aufgenommen werden.

**Schritt 7 – WireGuard starten und aktivieren**

```bash
wg-quick up wg0
systemctl enable wg-quick@wg0
wg show
```

`wg show` kontrolliert, ob das Interface läuft, welcher Port verwendet wird und ob ein Peer einen aktuellen Handshake hat.

**Schritt 8 – Client sicher übertragen**

Eine Client-Konfiguration kann als QR-Code in die offizielle WireGuard-App importiert werden. Der QR-Code enthält geheime Zugangsdaten und muss deshalb genauso geschützt werden wie die Konfigurationsdatei. Er gehört nicht in GitHub oder in öffentliche Screenshots.

### 11.4 Empfehlung: Tailscale-Subnet-Routing auf dem VPN-LXC

Der VPN-LXC (CT 100) ist in unserem Projekt kein WireGuard-Server. Er dient als Tailscale-Subnet-Router.

Empfohlene Reihenfolge:

1. Tailscale im LXC installieren und das Gerät am richtigen Tailscale-Konto anmelden.
2. IPv4-Forwarding aktivieren:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
```

3. Das interne Netz ankündigen:

```bash
tailscale up --advertise-routes=192.168.178.0/24
```

4. Die Route in der Tailscale-Administrationsoberfläche freigeben.
5. Auf dem Debian-Client die angekündigten Routen akzeptieren:

```bash
tailscale up --accept-routes
```

6. Die Verbindung vom Debian-Client zum Proxmox-Host testen:

```bash
ping -c 4 192.168.178.132
```

Wichtig ist die Unterscheidung: `--advertise-routes` kündigt ein Netzwerk an. Die Freigabe in der Administrationsoberfläche aktiviert diese Route für das Tailnet. `--accept-routes` sorgt auf dem Linux-Client dafür, dass angekündigte Routen übernommen werden.

### 11.5 Mobile Clients und Alternativen

Für die Client-Auswahl muss zwischen einer tatsächlich getesteten Lösung und einer grundsätzlich verfügbaren Alternative unterschieden werden.

| Client / Plattform | Stand in unserem Projekt | Empfehlung |
|---|---|---|
| WireGuard-App für iOS | Wurde für den Zugriff vom iPhone verwendet. | Für iPhone/iPad empfehlen wir die offizielle WireGuard-App. |
| WireGuard-App für Android | In unserem bisherigen Projektstand ist kein eigener Praxistest dokumentiert. | Gute nächste Testplattform; dieselbe Peer-Konfiguration kann mit eigenem Schlüsselpaar und eigener Tunnel-IP verwendet werden. |
| WireGuard für Windows / macOS | Kein eigener Gerätetest in diesem Projektstand dokumentiert. | Offizielle WireGuard-Anwendung verwenden, wenn ein Desktop-Client benötigt wird. |
| Tailscale-App für iOS/Android | Auf dem iPhone bewusst nicht als Client unseres finalen Aufbaus verwendet. Tailscale läuft auf Debian und im VPN-LXC. | Sinnvolle Alternative, wenn das Mobilgerät direkt Mitglied des Tailscale-Netzes werden darf. Das wäre aber eine andere Architektur und nicht mehr der gewünschte reine WireGuard-Zugang. |
| OpenVPN Connect | In der bisherigen Projektdokumentation ist kein praktischer Client-Test dokumentiert. | Als alternative VPN-Lösung kann OpenVPN betrachtet werden; vor einer Empfehlung sollte ein eigener Verbindungstest erfolgen. |

Die offizielle WireGuard-Installation stellt Clients für Android, iOS, Windows und macOS bereit. Das bedeutet jedoch nicht, dass alle Plattformen im Rahmen unseres Projekts getestet wurden. Siehe die offizielle [WireGuard-Installationsübersicht](https://www.wireguard.com/install/).

**Unsere Empfehlung:** Für ein Projekt mit dem Ziel „Das Handy soll ausschließlich WireGuard verwenden“ sollte die offizielle WireGuard-App des jeweiligen Betriebssystems eingesetzt werden. Jeder Client erhält ein eigenes Schlüsselpaar und eine eigene Tunnel-IP. Tailscale sollte nur dann direkt auf dem Handy installiert werden, wenn man bewusst die alternative Tailscale-Architektur nutzen möchte.

### 11.6 Testen: Fehler systematisch eingrenzen

Nicht sofort alle Komponenten gleichzeitig testen. Besser ist es, die Verbindung in Teilstrecken aufzubauen und jede einzeln zu prüfen.

| Test | Wo wird getestet? | Was wird damit geprüft? |
|---|---|---|
| `tailscale status` | Debian und VPN-LXC | Sind die Tailscale-Geräte verbunden? |
| `ip route` | Debian | Ist die Route zum Proxmox-LAN vorhanden? |
| `ping -c 4 192.168.178.132` | Debian | Kann Debian den Proxmox-Host über Tailscale erreichen? |
| `systemctl status wg-quick@wg0` | Debian | Läuft das WireGuard-Interface als Dienst? |
| `wg show` | Debian | Gibt es einen Peer und einen aktuellen Handshake? |
| Verbindung aus der WireGuard-App | iPhone | Kann das Handy den WireGuard-Tunnel aufbauen? |
| Zugriff auf `https://192.168.178.132:8006` | iPhone bei aktivem WireGuard | Ist die Proxmox-Weboberfläche über den gesamten Weg erreichbar? |

Ein fehlgeschlagener Ping beweist nicht immer, dass eine Verbindung vollständig defekt ist. Manche Systeme oder Firewalls blockieren ICMP. Deshalb bei Bedarf zusätzlich den Zugriff auf den eigentlichen Dienst testen, zum Beispiel die Proxmox-Weboberfläche über TCP-Port 8006.

### 11.7 Unsere wichtigsten Lessons Learned

- **Netzwerk zuerst verstehen:** Vor der Installation IP-Adressen, Subnetze, Gateways und Routing planen.
- **VPN ist nicht gleich Routing:** Ein erfolgreicher WireGuard-Handshake bedeutet noch nicht, dass interne Netzwerke erreichbar sind.
- **Beide Tunnel getrennt betrachten:** WireGuard endet auf Debian. Tailscale beginnt dort als separate Verbindung zum Proxmox-Netz.
- **Forwarding und Firewall prüfen:** Auf dem Debian-Client müssen IP-Forwarding, FORWARD-Regeln und NAT stimmen. Der VPN-LXC benötigt ebenfalls IP-Forwarding für seine Router-Aufgabe.
- **Subnet-Routen freigeben:** Eine angekündigte Tailscale-Route muss in der Administrationsoberfläche zugelassen sein.
- **In Etappen testen:** Erst Debian zu Tailscale, dann Debian zum Proxmox-LAN, anschließend iPhone über WireGuard bis zum Zielsystem.
- **Schlüssel schützen:** Private Schlüssel und QR-Codes niemals öffentlich speichern.
- **Dokumentation aktuell halten:** IP-Adressen, Schnittstellennamen und Konfigurationen können sich ändern. Änderungen sofort dokumentieren und keine vertraulichen Werte übernehmen.
- **Dauerbetrieb berücksichtigen:** Der Debian-Client und der VPN-LXC müssen verfügbar sein, damit der Zugriff funktioniert.

### 11.8 Beitrag jedes Teammitglieds – Vorlage

Jedes Teammitglied ergänzt für die von ihm umgesetzte Komponente einen eigenen Erfahrungsbericht. So wird sichtbar, wer welchen Teil entwickelt und getestet hat.

```text
Name des Teammitglieds: Alexander
### Mein Projektbeitrag – WireGuard und Tailscale

Ich habe den WireGuard-Server auf einem separaten Debian-Client eingerichtet und mit unserem bestehenden Tailscale-Netzwerk verbunden.

Dazu gehörten die Installation, die Erstellung der Schlüssel, die Konfiguration von WireGuard sowie die Einrichtung von IP-Forwarding, Firewall- und NAT-Regeln.

Unser Ziel war, dass sich ein iPhone ausschließlich über WireGuard verbinden kann und trotzdem Zugriff auf unser internes Proxmox-Netzwerk erhält. Dafür leitet der Debian-Client den Datenverkehr über Tailscale an den VPN-LXC auf Proxmox weiter.

**Meine wichtigste Erkenntnis:** Eine VPN-Verbindung allein reicht nicht aus. Routing, IP-Forwarding und Firewall-Regeln müssen ebenfalls richtig eingerichtet sein, damit die verschiedenen Netzwerke miteinander kommunizieren können.

**Meine Empfehlung:** Zuerst jede VPN-Verbindung einzeln testen und anschließend miteinander verbinden. Private Schlüssel sollten außerdem niemals öffentlich gespeichert werden.


### Beitrag von Kenny 

 Projektplanung:  Mitarbeit an der Planung: Festlegung des Aufbaus (Strukturplan), Auswahl der Zielobjekte und Vorgehen im Projekt. Schaffung eines klaren Rahmens, damit alle weiteren Schritte auf einer gemeinsamen Grundlage aufbauen.
Schutzbedarfsanalyse: Mitgestaltung der Bewertung von VMs, VPN-Tunnel und Clients (Windows, Android, iOS) nach den Schutzzielen Vertraulichkeit, Integrität und Verfügbarkeit. Ermittlung, welche Komponenten wie stark geschützt werden müssen, damit Sicherheitsmaßnahmen gezielt dort ansetzen, wo sie den größten Nutzen haben.
Risikoanalyse: Mitarbeit bei der Ermittlung und Bewertung realistischer Gefährdungen für die einzelnen Zielobjekte durch die Elementaren Gefährunden des BSI (G.01-G.047). Erkennen der größten Risiken und Festlegen, welche Schwachstellen zuerst behoben werden sollten.
Modellierung nach BSI IT-Grundschutz: Mitgestaltung der Zuordnung der Bausteine SYS.1.5 Virtualisierung, NET.3.3 VPN und NET.3.2 Firewall zu den Zielobjekten sowie Prüfung der jeweiligen Anforderungen. Vergleich der Umgebung mit einem anerkannten Sicherheitsstandard, um Lücken nachvollziehbar aufzuzeigen

### Beitrag von Hennes

Im Rahmen des Projekts war ich gemeinsam mit Kenny Kleeberg an der Bearbeitung des Projektplans beteiligt. Dabei wirkten wir an der Festlegung der einzelnen Arbeitsschritte sowie am organisatorischen und zeitlichen Ablauf des Projekts mit.
Darüber hinaus beteiligte ich mich an der Schutzbedarfsanalyse und der Risikoanalyse. Hierbei wurden die betrachteten Zielobjekte hinsichtlich ihres Schutzbedarfs bewertet sowie relevante Gefährdungen und mögliche Risiken ermittelt. Außerdem erstellte und bearbeitete ich die Strukturpläne, die als Grundlage für die weitere Untersuchung der IT-Umgebung dienten.
Bei der Beschreibung des Ist- und Sollzustands wirkte ich ebenfalls mit, wobei ich insbesondere für die Ausarbeitung des Sollzustands verantwortlich war. Zusätzlich erstellte ich im Bereich der Prozessbausteine die Datei **„Checkliste_NET.3.2.xlsx“**, in der die Anforderungen des BSI-Bausteins NET.3.2 Firewall strukturiert erfasst und bearbeitet wurden.
Während des gesamten Projektverlaufs stimmte ich mich regelmäßig mit meinem Team über den aktuellen Bearbeitungsstand, offene Aufgaben und die weitere Vorgehensweise ab. Wichtige Absprachen, Entscheidungen und Änderungen, die den Ablauf des Projekts betrafen, hielt ich fortlaufend schriftlich fest, um eine transparente und nachvollziehbare Projektdokumentation sicherzustellen.

### Zielsetzung

Ziel des Projekts war es, den VPN-Tunnel zwischen dem Proxmox-Host und den Clients so sicher wie möglich zu gestalten. Gleichzeitig sollten der Virtualisierungshost und die darauf betriebenen virtuellen Maschinen wirksam vor Angriffen geschützt werden. Als Grundlage dienten die Schutzbedarfsanalyse, die Risikoanalyse und die Modellierung nach BSI IT-Grundschutz. So wurden Sicherheitsmaßnahmen nicht nach Gefühl, sondern strukturiert und nachvollziehbar ausgewählt.

### Begründung zum Baustein NET.3.2 Firewall

Die Anforderungen des Bausteins NET.3.2 wurden in der Modellierung bewusst mit dem Umsetzungsstatus „Nein" bewertet. In der begrenzten Projektzeit war keine eigene Firewall eingeplant. Statt eine unvollständige oder nur provisorische Firewall aufzubauen, die eine trügerische Sicherheit vermittelt hätte, hat sich das Team für eine spätere, vollständige Umsetzung entschieden. Eine Firewall ist ein zentrales Sicherheitselement. Sie soll deshalb in einem eigenen Schritt mit ausreichend Zeit sorgfältig geplant, eingerichtet und getestet werden. Die offenen Anforderungen sind damit dokumentiert und dienen als Grundlage für diese Erweiterung.


```

---

## 12. Quellen und weiterführende Informationen

- [WireGuard – Offizielle Installationsübersicht](https://www.wireguard.com/install/) – unterstützte Plattformen und Installationswege.
- [Tailscale – Subnet Router](https://tailscale.com/docs/features/subnet-routers) – Erklärung und Einrichtung von Subnet-Routen, IP-Forwarding und Routenfreigabe.
- [Tailscale – Subnet Router einrichten](https://tailscale.com/docs/features/subnet-routers/how-to/setup) – praktische Schrittfolge für Linux-Subnet-Router.

---

## 13. Kurzfazit

Das Projekt stellt einen Fernzugriff vom iPhone in das Proxmox-Netzwerk bereit. Das iPhone verbindet sich ausschließlich über WireGuard mit dem Debian-Client. Debian leitet den Verkehr über seine Tailscale-Verbindung weiter. Der bestehende VPN-LXC auf Proxmox stellt dafür die Subnet-Route `192.168.178.0/24` bereit.

Die Dienste sind bewusst aufgeteilt: WireGuard ist der Zugangspunkt für das iPhone, Tailscale verbindet die Server und Netze im Hintergrund. Der separate Debian-Client hält die VPN-Funktion vom Proxmox-Hypervisor getrennt.

**Ergebnis:** Die vollständige Verbindung wurde nach Angaben des Projektteams am 03.12.2026 erfolgreich eingerichtet und getestet. Für den Betrieb müssen der Debian-Client, WireGuard und Tailscale verfügbar sein.
