# Arbeitsbericht

|  |  |
| :--- | :--- |
| **Datum:** | 14.12.2026 |
| **Thema:** | Host Discovery |
| **Name:** | Elia Albenberger |
| **Klasse:** | 3AHITS |
| **Fach:** | ITSE Uebungen |
|||

# Uebersicht

- ****Aufbau****
- ****Nicht Anwesend gewesen****
- ****Übung 2.4 (Host Discovery)****
- ****Übung 2.5 (Host Discovery mit ARP)****
- ****Übung 2.6 (Alternativen)****

## Aufbau
Hab metasploitable noch installieren müssen.
Kali-Linux hatte ich noch. Beide gleich ins Bridged setzen.
![alt text](image.png)

## Nicht Anwesend gewesen
- Übung 2.1 (ping)
- Übung 2.2 (ping-Skript)
- Übung 2.3 (ping-Skript – Erweiterungen)


## Übung 2.4 (Host Discovery)

- Mit ```nmap```kann man aktive Hosts in einem Netzwerk identifizieren.

- ```nmap [ip adresse mit 0 am ende also 192.168.18.0] [Netzwerkgröße/24]```

```sh
┌──(kali㉿kali)-[~]
└─$ nmap 192.168.18.0/24 
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-14 04:19 EST
Nmap scan report for 192.168.18.50
Host is up (0.00013s latency).
Not shown: 994 closed tcp ports (reset)
PORT     STATE SERVICE
135/tcp  open  msrpc
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
902/tcp  open  iss-realsecure
912/tcp  open  apex-mesh
3389/tcp open  ms-wbt-server
MAC Address: 60:A4:B7:75:6F:A5 (TP-Link Limited)

Nmap scan report for 192.168.18.52
Host is up (0.00053s latency).
All 1000 scanned ports on 192.168.18.52 are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: 00:0C:29:8A:E9:BC (VMware)

Nmap scan report for 192.168.18.69
Host is up (0.00067s latency).
Not shown: 999 filtered tcp ports (no-response)
PORT     STATE SERVICE
3389/tcp open  ms-wbt-server
MAC Address: 60:A4:B7:75:7B:13 (TP-Link Limited)

Nmap scan report for 192.168.18.254
Host is up (0.00046s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE
23/tcp open  telnet
MAC Address: 1C:DF:0F:CA:41:01 (Cisco Systems)

Nmap scan report for 192.168.18.51
Host is up (0.0000070s latency).
All 1000 scanned ports on 192.168.18.51 are in ignored states.
Not shown: 1000 closed tcp ports (reset)

Nmap done: 256 IP addresses (5 hosts up) scanned in 20.13 seconds
```

Nmap untersucht hier das 198.168.18.0/24 Netzwerk und hat 5 aktive Hosts gefunden und man kann deren informationen herauslesen:

| IP-Adresse       | Status | Offene Ports          | Erkannte Dienste                  | MAC-Adresse           | Hersteller       |
|------------------|--------|-----------------------|-----------------------------------|-----------------------|------------------|
| 192.168.18.50    | Up     | 135, 139, 445, 902, 912, 3389 | MSRPC, NetBIOS, SMB, RDP u. a. | 60:A4:B7:75:6F:A5 | TP-Link Limited  |
| 192.168.18.52    | Up     | Keine                 | Keine                             | 00:0C:29:8A:E9:BC    | VMware           |
| 192.168.18.69    | Up     | 3389                  | MS-RDP                            | 60:A4:B7:75:7B:13    | TP-Link Limited  |
| 192.168.18.254   | Up     | 23                    | Telnet                            | 1C:DF:0F:CA:41:01    | Cisco Systems    |
| 192.168.18.51    | Up     | Keine                 | Keine                             | Nicht erkannt        | Nicht erkannt    |

Den hersteller des Gerätes erkennt nmap an der MAC-Adresse

## Übung 2.5 (Host Discovery mit ARP)

Auf Metasploitable ICMP Echo Requests ignorieren, durch folgende Konfiguration:  
```$ sudo sysctl -w net.ipv4.icmp_echo_ignore_all=1```

![alt text](image-2.png)

```sh

┌──(kali㉿kali)-[~]
└─$ ping 192.168.59.142
PING 192.168.59.142 (192.168.59.142) 56(84) bytes of data.
```
Der Ping bleibt "Stecken" oder so es passiert **nichts**:

bei sudo nmap -sn <Subnetz> wird folgendes gefunden  
darunter auch die ip von metasploitable ```192.168.18.54```

```sh

┌──(kali㉿kali)-[~]
└─$ sudo nmap -sn 192.168.18.54/24
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-14 05:08 EST
Nmap scan report for 192.168.18.50
Host is up (0.00024s latency).
MAC Address: 60:A4:B7:75:6F:A5 (TP-Link Limited)
Nmap scan report for 192.168.18.52
Host is up (0.0012s latency).
MAC Address: 00:0C:29:8A:E9:BC (VMware)
Nmap scan report for 192.168.18.53
Host is up (0.0016s latency).
MAC Address: 00:0C:29:E3:C8:E4 (VMware)
Nmap scan report for 192.168.18.54
Host is up (0.0011s latency).
MAC Address: 00:0C:29:88:D5:FC (VMware)
Nmap scan report for 192.168.18.69
Host is up (0.00086s latency).
MAC Address: 60:A4:B7:75:7B:13 (TP-Link Limited)
Nmap scan report for 192.168.18.254
Host is up (0.00072s latency).
MAC Address: 1C:DF:0F:CA:41:01 (Cisco Systems)
Nmap scan report for 192.168.18.51
Host is up.
Nmap done: 256 IP addresses (7 hosts up) scanned in 15.26 seconds
```       

- ```sudo nmap -sn 192.168.18.54/24``` Im Wireshark sieht man das ganz viele ARP request verschickt werden an verschiedene Adressen

- ```nmap -sn 192.168.18.54/24``` Auch ohne sudo werden lauter ARP requests verschickt an die Adressen

 **Fazit: Ich sehe keinen unterschied**

 Normalerweise prüft nmap, ob ein Host erreichbar ist, indem es unter anderem ICMP Echo Requests (Ping) sendet.

Durch den Befehl
```
sudo sysctl -w net.ipv4.icmp_echo_ignore_all=1
```
ignoriert Metasploitable diese Ping-Anfragen und antwortet nicht darauf.

nmap verwendet bei einem Scan mit -sn aber zusätzlich andere Methoden zur Host-Erkennung:

ARP-Requests: Im lokalen Netzwerk fragt Kali nach der MAC-Adresse der Ziel-IP.

ARP-Replies: Metasploitable antwortet auf die ARP-Anfrage mit seiner MAC-Adresse.

Dadurch erkennt nmap, dass Metasploitable aktiv ist, obwohl es nicht auf Pings antwortet.


## Übung 2.6 (Alternativen)

Gefundene Werkzeuge:

| Werkzeug | Methode | Geeignet für | Einschränkung |
|---|---|---|---|
| `arp-scan` | Aktive ARP-Anfragen | Lokales Ethernet- oder WLAN-Netz | Funktioniert nicht über Router hinweg |
| `netdiscover` | Aktive oder passive ARP-Erkennung | Lokale Netze und schnelle Inventarisierung | Auf Layer 2 begrenzt |
| `masscan` | Sehr schnelle TCP-SYN-Scans | Große autorisierte Netze | Kann hohe Netzlast erzeugen |
| `arpwatch` | Passive ARP-Beobachtung | Langfristige Geräteerkennung | Erkennt Geräte nur bei ARP-Aktivität |


