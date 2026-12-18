---
hide:
  - navigation
---

# Ubuntu Server Installation in einer VM

## Ziel

Eine virtuelle Maschine (VM) mit Ubuntu Server erstellen, per SSH erreichbar machen und einen Snapshot anlegen.

## 1. Vorbereitung

### 1.1 VMware Workstation Player installieren

Der VMware Workstation Player ist kostenlos für den privaten Gebrauch. Installationsanleitung: [pureinfotech.com - VMware Workstation installieren](https://pureinfotech.com/download-install-vmware-workstation-pro-free-windows/)

1. Auf der VMware-Seite den **Workstation Player** für Windows herunterladen (Download-Seite von Broadcom/VMware, ggf. Konto anlegen).
2. Installationsdatei ausführen und die Standardeinstellungen übernehmen.
3. Nach der Installation VMware Workstation Player starten.

!!! note "macOS"
    VMware Workstation Player gibt es nicht für macOS. Stattdessen **VMware Fusion Player** (kostenlos für Privatnutzung) oder [UTM](https://mac.getutm.app/) verwenden. Bei Apple Silicon (arm64) das ARM-ISO laden.

### 1.2 Ubuntu Server ISO herunterladen

1. Die Seite [ubuntu.com/download/server](https://ubuntu.com/download/server) öffnen.
2. Die **richtige Architektur** wählen:
    - Windows-PC mit AMD- oder Intel-Prozessor: **x86_64 (AMD64)**
    - Mac mit Apple Silicon (M1-M4) oder andere ARM-Systeme: **ARM64**
3. Die ISO-Datei (ca. 2-3 GB) herunterladen und sich den Speicherort merken.

!!! tip "Architektur prüfen"
    Windows (PowerShell): `echo $env:PROCESSOR_ARCHITECTURE` (`AMD64` = x86_64)  
    macOS / Linux: `uname -m` (`x86_64` bzw. `arm64`/`aarch64`)

## 2. VM erstellen

1. In VMware: **Create a New Virtual Machine** wählen.
2. **Installer disc image file (iso)** auswählen und die heruntergeladene Ubuntu-Server-ISO angeben.
3. Gastbetriebssystem: **Linux**, Version: **Ubuntu 64-bit** (bei ARM ggf. passende Version wählen).
4. Name der VM vergeben (z. B. `syt-server`) und Speicherort festlegen.
5. Festplatte: Standardgröße (mindestens 20 GB) wählen, **Store virtual disk as a single file**.
6. **Customize Hardware** öffnen und einstellen:
    - **Memory:** `4 GB`
    - **Processors:** `2` Cores
    - **Network Adapter:** **NAT**
7. **Finish** klicken.

!!! note "macOS"
    In VMware Fusion bzw. UTM sind die Schritte ähnlich. Die Einstellungen (4 GB RAM, 2 Cores, NAT) bleiben gleich.

## 3. Ubuntu Server installieren

Die VM starten. Der Installer ist textbasiert, die Navigation erfolgt mit den Pfeiltasten, `Tab` und `Enter`. Mit `Leertaste` werden Auswahlen (z. B. SSH) markiert.

| Schritt             | Auswahl                                                      | Erklärung                                                                                                                  |
| ------------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| 1. Start            | **Try or Install Ubuntu Server**                             | Direkt installieren. "Try" startet nur das System ohne Installation.                                                       |
| 2. Sprache          | **English** oder **Deutsch**                                 | Bestimmt die Sprache des Installers. Die Systemsprache kann später geändert werden.                                        |
| 3. Tastaturlayout   | **German** (oder passendes Layout)                           | Ohne passendes Layout stimmen Passwort-Zeichen (z. B. `z`/`y`) nicht. Im Test-Feld prüfen.                                 |
| 4. Installationstyp | **Ubuntu Server** (Default)                                  | Minimale Installation ohne grafische Oberfläche. Für Server ausreichend.                                                   |
| 5. Netzwerk         | **Default (DHCP)**                                           | Bei NAT bekommt die VM automatisch eine IP-Adresse. Die IP wird angezeigt, notieren (z. B. `192.168.x.x` oder `10.0.x.x`). |
| 6. Proxy            | **leer lassen**                                              | Kein Proxy im Schulnetz / zu Hause nötig.                                                                                  |
| 7. Mirror           | **Default**                                                  | Ubuntu-Standard-Paketquelle. Nicht ändern.                                                                                 |
| 8. Storage          | **Use an entire disk** (Default) -> **Done** -> **Continue** | Die gesamte virtuelle Festplatte wird verwendet. Bestätigung mit **Continue**.                                             |
| 9. Profil           | Servername, Benutzername, Passwort                           | Siehe Abschnitt 3.1.                                                                                                       |
| 10. Ubuntu Pro      | **Skip for now**                                             | Für diese Übung nicht nötig.                                                                                               |
| 11. SSH             | **Install OpenSSH server** mit `Leertaste` markieren         | Pflicht, sonst funktioniert SSH nicht.                                                                                     |
| 12. Server-Snaps    | Nichts auswählen -> **Done**                                 | Zusätzliche Snaps werden später bei Bedarf installiert.                                                                    |

### 3.1 Profil: Namen, Passwort und Passwort-Manager

- **Your name:** Vor- und Nachname
- **Your server's name:** z. B. `syt-server` (Kleinbuchstaben, keine Leerzeichen)
- **Pick a username:** z. B. `dominik` (wird für SSH benötigt)
- **Choose a password:** starkes Passwort wählen

!!! warning "Passwort sichern"
    Das Passwort unbedingt in einem **Passwort-Manager** speichern (z. B. Bitwarden, KeePassXC oder der Passwort-Manager des Browsers). Ohne Passwort gibt es keinen Zugriff mehr auf die VM. Zusätzlich Servername, Benutzername und IP notieren.

### 3.2 Installation abschließen

1. Nach dem Ende der Installation **Reboot Now** wählen.
2. Falls aufgefordert, das Installationsmedium entfernen (VM-Einstellungen -> CD/DVD -> Disconnect) und mit `Enter` bestätigen.
3. Mit Benutzername und Passwort anmelden.

## 4. Erste Einrichtung

Nach dem Login im Terminal der VM:

```bash
# IP-Adresse der VM herausfinden (für SSH)
ip a

# Paketlisten aktualisieren und installierte Pakete aktualisieren
sudo apt update
sudo apt upgrade -y

# Internetverbindung testen
ping -c 4 8.8.8.8
ping -c 4 ubuntu.com
```

!!! note
    `ping ubuntu.com` muss erfolgreich sein. Schlägt `ping 8.8.8.8` fehl, liegt das Problem beim NAT oder beim Netzwerk des Hosts.

## 5. SSH-Verbindung vom Host

Vom Host-Terminal (**nicht** in der VM) verbinden:

```bash
ssh vm_username@vm_ip
```

Beim ersten Verbinden mit `yes` bestätigen und das Passwort eingeben.

## 6. Snapshot erstellen

Ein Snapshot sichert den aktuellen Zustand der VM, damit man bei Fehlern später dorthin zurückkehren kann.

1. VM herunterfahren: `sudo shutdown now`
2. In VMware: **VM -> Snapshot -> Take Snapshot** (bzw. das Snapshot-Menü im Player)
3. Name vergeben, z. B. `Basis-Installation`
4. VM wieder starten und per SSH prüfen, ob alles funktioniert.

!!! note "Hinweis"
    Der Snapshot muss nach der Basis-Installation und den Updates erstellt werden, aber vor den weiteren Installationen in Abschnitt 7.


## 7. Checkliste

- [ ] VMware Workstation Player installiert
- [ ] Ubuntu Server ISO (richtige Architektur) heruntergeladen
- [ ] VM mit 4 GB RAM, 2 Cores und NAT erstellt
- [ ] Installation mit SSH-Server abgeschlossen
- [ ] Passwort im Passwort-Manager gespeichert
- [ ] `sudo apt update && sudo apt upgrade` erfolgreich
- [ ] Internetverbindung getestet (`ping ubuntu.com`)
- [ ] SSH-Verbindung vom Host funktioniert
- [ ] Snapshot erstellt



## Quellen

* [Ubuntu Server Download](https://ubuntu.com/download/server)
* [pureinfotech - VMware Workstation installieren](https://pureinfotech.com/download-install-vmware-workstation-pro-free-windows/)

-----

*Version: 20261218v1*
