<div align="center">

<img src="assets/logo.png" width="300" alt="RedCore – Red Team Tools">

# RedCore

**Kuratiertes Offensiv-Arsenal von [SR/CORE](https://www.srcore.de)**
Werkzeuge, Frameworks und Ressourcen für Penetrationstests und Red-Team-Einsätze, sortiert nach MITRE ATT&CK.

[![Website](https://img.shields.io/badge/Website-srcore.de-FF1744?labelColor=020405)](https://www.srcore.de)
[![Gegenstück](https://img.shields.io/badge/Gegenst%C3%BCck-BlueCore-5B8DEF?labelColor=020405)](https://github.com/SRC0R3/BlueCore)
[![Framework](https://img.shields.io/badge/Struktur-MITRE%20ATT%26CK-FF1744?labelColor=020405)](https://attack.mitre.org/)
[![Sprache](https://img.shields.io/badge/Sprache-Deutsch-F4F5F3?labelColor=020405)](#)

</div>

> [!CAUTION]
> **Nur für autorisierte Tests.** Alles hier ist für Lern-, Labor- und beauftragte Sicherheitsprüfungen gedacht. Wer ohne schriftliche Erlaubnis fremde Systeme angreift, macht sich strafbar (u. a. §§ 202a–202c, 303a, 303b StGB). Erst Scope und Freigabe klären, dann loslegen.

> [!TIP]
> Dein Gegenüber verteidigt? Das passende Defensiv-Arsenal findest du in **[BlueCore](https://github.com/SRC0R3/BlueCore)**.

**Legende:** 🐧 Linux · 🪟 Windows · 🍎 macOS · 🌐 Web/Online · 🐍 Python · 🗄️ archiviert, aber noch nützlich

---

## Inhalt

| # | Phase | ATT&CK |
|---|---|---|
| 01 | [Aufklärung](#01--aufklärung) | TA0043 |
| 02 | [Vorbereitung & Payloads](#02--vorbereitung--payloads) | TA0042 |
| 03 | [Erstzugriff](#03--erstzugriff) | TA0001 |
| 04 | [Ausführung](#04--ausführung) | TA0002 |
| 05 | [Persistenz](#05--persistenz) | TA0003 |
| 06 | [Rechteausweitung](#06--rechteausweitung) | TA0004 |
| 07 | [Tarnung](#07--tarnung) | TA0005 |
| 08 | [Zugangsdaten](#08--zugangsdaten) | TA0006 |
| 09 | [Umgebung erkunden](#09--umgebung-erkunden) | TA0007 |
| 10 | [Seitliche Bewegung & Pivoting](#10--seitliche-bewegung--pivoting) | TA0008 |
| 11 | [Daten sammeln](#11--daten-sammeln) | TA0009 |
| 12 | [Command & Control](#12--command--control) | TA0011 |
| 13 | [Exfiltration](#13--exfiltration) | TA0010 |
| 14 | [Angriffssimulation](#14--angriffssimulation) | – |
| 15 | [Labore & Lernen](#15--labore--lernen) | – |
| ⚡ | [Spickzettel](#-spickzettel) | – |

---

## 01 · Aufklärung

Bevor irgendwas passiert: Angriffsfläche verstehen. Subdomains, offene Ports, Webinhalte, geleakte Secrets.

| Tool | Wofür | Plattform |
|---|---|---|
| [Nmap](https://github.com/nmap/nmap) | Der Klassiker für Port-, Dienst- und OS-Erkennung, erweiterbar mit NSE-Skripten | 🐧 🪟 🍎 |
| [masscan](https://github.com/robertdavidgraham/masscan) | Portscanner für sehr große Netzbereiche in kurzer Zeit | 🐧 🪟 🍎 |
| [naabu](https://github.com/projectdiscovery/naabu) | Schneller, schlanker Portscanner, gut in Pipelines | 🐧 🪟 🍎 |
| [Amass](https://github.com/owasp-amass/amass) | Tiefes Subdomain-Mapping aus vielen Quellen | 🐧 🪟 🍎 |
| [subfinder](https://github.com/projectdiscovery/subfinder) | Passive Subdomain-Suche, flott und skriptbar | 🐧 🪟 🍎 |
| [httpx](https://github.com/projectdiscovery/httpx) | Prüft massenhaft Hosts auf Webserver, Titel, Status, Technologien | 🐧 🪟 🍎 |
| [katana](https://github.com/projectdiscovery/katana) | Web-Crawler, findet Endpunkte und JS-Dateien | 🐧 🪟 🍎 |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | Template-basierter Schwachstellenscanner mit riesiger Community-Bibliothek | 🐧 🪟 🍎 |
| [ffuf](https://github.com/ffuf/ffuf) | Fuzzer für Verzeichnisse, Parameter und vHosts | 🐧 🪟 🍎 |
| [feroxbuster](https://github.com/epi052/feroxbuster) | Rekursive Content-Discovery in Rust | 🐧 🪟 🍎 |
| [Gobuster](https://github.com/OJ/gobuster) | Brute-Force für Pfade, DNS und vHosts | 🐧 🪟 🍎 |
| [gowitness](https://github.com/sensepost/gowitness) | Screenshots von vielen Webseiten für schnelle Sichtung | 🐧 🪟 🍎 |
| [theHarvester](https://github.com/laramies/theHarvester) | E-Mails, Namen und Hosts aus öffentlichen Quellen | 🐧 🐍 |
| [SpiderFoot](https://github.com/smicallef/spiderfoot) | Automatisiertes OSINT mit Web-Oberfläche | 🐧 🐍 |
| [dnsrecon](https://github.com/darkoperator/dnsrecon) | DNS-Records, Zonentransfers, Brute-Force | 🐧 🐍 |
| [enum4linux-ng](https://github.com/cddmp/enum4linux-ng) | SMB/LDAP-Infos von Windows- und Samba-Hosts | 🐧 🐍 |
| [TruffleHog](https://github.com/trufflesecurity/trufflehog) | Sucht Secrets in Git-Repos, Buckets und mehr | 🐧 🪟 🍎 |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Findet Passwörter und Keys in Git-Historien | 🐧 🪟 🍎 |
| [Shodan](https://www.shodan.io/) | Suchmaschine für internetfähige Geräte und Dienste | 🌐 |
| [crt.sh](https://crt.sh/) | Certificate-Transparency-Logs, ideal für Subdomains | 🌐 |

## 02 · Vorbereitung & Payloads

Infrastruktur und Payloads, die zum Ziel passen.

| Tool | Wofür | Plattform |
|---|---|---|
| [msfvenom](https://github.com/rapid7/metasploit-framework) | Payload-Generator aus dem Metasploit-Framework | 🐧 🪟 🍎 |
| [Donut](https://github.com/TheWover/donut) | Macht aus .NET-Assemblies, EXEs und DLLs positionsunabhängigen Shellcode | 🐧 🪟 |
| [Invoke-Obfuscation](https://github.com/danielbohannon/Invoke-Obfuscation) | Verschleiert PowerShell-Befehle und Skripte | 🪟 |
| [Chimera](https://github.com/tokyoneon/Chimera) | Obfuskiert PowerShell-Skripte gegen Signaturerkennung | 🐧 |

## 03 · Erstzugriff

Der erste Fuß in der Tür: Phishing, Passwort-Spraying, physischer Zugang.

| Tool | Wofür | Plattform |
|---|---|---|
| [GoPhish](https://github.com/gophish/gophish) | Phishing-Kampagnen planen, versenden und auswerten | 🐧 🪟 🍎 |
| [Evilginx](https://github.com/kgretzky/evilginx2) | Reverse-Proxy-Phishing, das auch Session-Cookies (MFA) abgreift | 🐧 |
| [Social-Engineer Toolkit](https://github.com/trustedsec/social-engineer-toolkit) | Baukasten für Social-Engineering-Angriffe | 🐧 🐍 |
| [NetExec](https://github.com/Pennyw0rth/NetExec) | Passwort-Spraying und Zugriffstests gegen SMB, LDAP, WinRM, MSSQL u. v. m. | 🐧 🐍 |
| [TREVORspray](https://github.com/blacklanternsecurity/TREVORspray) | Spraying gegen Microsoft 365/Entra ID mit Proxy-Rotation | 🐧 🐍 |
| [Hydra](https://github.com/vanhauser-thc/thc-hydra) | Online-Brute-Force für dutzende Protokolle 🗄️ | 🐧 |
| [CUPP](https://github.com/Mebus/cupp) | Baut Passwortlisten aus persönlichen Infos einer Zielperson | 🐧 🐍 |
| [Bash Bunny](https://shop.hak5.org/products/bash-bunny) | USB-Angriffsplattform für physische Tests | 🔌 |

## 04 · Ausführung

Code auf dem Ziel zum Laufen bringen, am liebsten mit Bordmitteln.

| Tool | Wofür | Plattform |
|---|---|---|
| [Impacket](https://github.com/fortra/impacket) | Python-Bibliothek und Skripte für SMB, MSRPC, Kerberos (psexec, wmiexec, …) | 🐧 🐍 |
| [SharpCollection](https://github.com/Flangvik/SharpCollection) | Vorkompilierte C#-Offensivtools für verschiedene .NET-Versionen | 🪟 |
| [LOLBAS](https://lolbas-project.github.io/) | Katalog von Windows-Bordmitteln, die sich zweckentfremden lassen | 🪟 🌐 |
| [GTFOBins](https://gtfobins.github.io/) | Das Gleiche für Unix: Binaries für Shells, Dateizugriff, SUID-Tricks | 🐧 🌐 |
| [PowerSploit](https://github.com/PowerShellMafia/PowerSploit) | PowerShell-Module für Ausführung, Recon und Privesc 🗄️ | 🪟 |

## 05 · Persistenz

Zugang halten, auch nach Neustart oder Passwortwechsel.

| Tool | Wofür | Plattform |
|---|---|---|
| [Metasploit Post-Module](https://github.com/rapid7/metasploit-framework) | Fertige Persistenz-Module für Windows, Linux und macOS | 🐧 🪟 🍎 |
| [Autoruns](https://learn.microsoft.com/sysinternals/downloads/autoruns) | Zeigt alle Autostart-Orte. Ideal, um eigene Persistenz zu prüfen (und zu entfernen) | 🪟 |
| [Sliver Implants](https://github.com/BishopFox/sliver) | C2-Implants mit eingebauten Persistenz-Optionen | 🐧 🪟 🍎 |

## 06 · Rechteausweitung

Vom normalen User zu root bzw. SYSTEM.

| Tool | Wofür | Plattform |
|---|---|---|
| [PEASS-ng](https://github.com/peass-ng/PEASS-ng) | linPEAS & winPEAS: findet Privesc-Pfade automatisch | 🐧 🪟 🍎 |
| [linux-exploit-suggester](https://github.com/The-Z-Labs/linux-exploit-suggester) | Gleicht Kernel-Version mit bekannten Exploits ab | 🐧 |
| [pspy](https://github.com/DominicBreuker/pspy) | Beobachtet Prozesse und Cronjobs ohne root | 🐧 |
| [BeRoot](https://github.com/AlessandroZ/BeRoot) | Prüft typische Fehlkonfigurationen auf Windows, Linux, macOS | 🐧 🪟 🍎 |
| [Seatbelt](https://github.com/GhostPack/Seatbelt) | Umfangreiche Host-Checks unter Windows (C#) | 🪟 |
| [GodPotato](https://github.com/BeichenDream/GodPotato) | Von Dienstkonto (SeImpersonate) zu SYSTEM | 🪟 |
| [PrintSpoofer](https://github.com/itm4n/PrintSpoofer) | Ebenfalls SeImpersonate → SYSTEM über den Spooler 🗄️ | 🪟 |

## 07 · Tarnung

Unentdeckt bleiben und Schutzmechanismen verstehen.

| Tool | Wofür | Plattform |
|---|---|---|
| [Invoke-Obfuscation](https://github.com/danielbohannon/Invoke-Obfuscation) | PowerShell bis zur Unkenntlichkeit verschleiern | 🪟 |
| [Chimera](https://github.com/tokyoneon/Chimera) | Skript-Obfuskierung gegen AMSI-Signaturen | 🐧 |
| [Donut](https://github.com/TheWover/donut) | In-Memory-Ausführung statt Dateien auf der Platte | 🐧 🪟 |
| [Sysinternals Suite](https://learn.microsoft.com/sysinternals/) | Prozesse, Handles und Dienste verstehen, um Erkennung zu testen | 🪟 |

## 08 · Zugangsdaten

Passwörter, Hashes, Tickets und Zertifikate.

| Tool | Wofür | Plattform |
|---|---|---|
| [Mimikatz](https://github.com/gentilkiwi/mimikatz) | Credentials, Hashes und Kerberos-Tickets aus Windows | 🪟 |
| [pypykatz](https://github.com/skelsec/pypykatz) | Mimikatz in Python, wertet z. B. LSASS-Dumps offline aus | 🐧 🐍 |
| [Rubeus](https://github.com/GhostPack/Rubeus) | Kerberos-Werkzeugkasten: Kerberoasting, AS-REP-Roasting, Ticket-Tricks | 🪟 |
| [Certipy](https://github.com/ly4k/Certipy) | Findet und nutzt Schwachstellen in AD-Zertifikatsdiensten (ADCS) | 🐧 🐍 |
| [kerbrute](https://github.com/ropnop/kerbrute) | Usernamen per Kerberos prüfen und Passwörter sprayen | 🐧 🪟 🍎 |
| [Responder](https://github.com/lgandx/Responder) | LLMNR/NBT-NS/mDNS-Poisoning, fängt NetNTLM-Hashes ab | 🐧 🐍 |
| [LaZagne](https://github.com/AlessandroZ/LaZagne) | Liest gespeicherte Passwörter aus Browsern, Mail, WLAN, … | 🪟 🐧 🍎 |
| [Hashcat](https://github.com/hashcat/hashcat) | GPU-Passwortcracker für hunderte Hash-Typen | 🐧 🪟 🍎 |
| [John the Ripper](https://github.com/openwall/john) | Vielseitiger Cracker inkl. `*2john`-Konvertern | 🐧 🪟 🍎 |

## 09 · Umgebung erkunden

Wer ist wer im Netz, und welcher Weg führt zum Domain Admin?

| Tool | Wofür | Plattform |
|---|---|---|
| [BloodHound CE](https://github.com/SpecterOps/BloodHound) | Visualisiert Angriffspfade im Active Directory als Graph | 🐧 🪟 🍎 |
| [SharpHound](https://github.com/SpecterOps/SharpHound) | Sammler für BloodHound | 🪟 |
| [ldapdomaindump](https://github.com/dirkjanm/ldapdomaindump) | AD-Infos per LDAP als HTML/JSON | 🐧 🐍 |
| [ADRecon](https://github.com/adrecon/ADRecon) | Ausführlicher AD-Bericht als Excel | 🪟 |
| [PingCastle](https://github.com/netwrix/pingcastle) | AD-Sicherheitscheck mit Risiko-Score | 🪟 |
| [PowerView](https://github.com/PowerShellMafia/PowerSploit/tree/master/Recon) | Klassische AD-Enumeration in PowerShell 🗄️ | 🪟 |

## 10 · Seitliche Bewegung & Pivoting

Von einem Host zum nächsten, durch Netzsegmente hindurch.

| Tool | Wofür | Plattform |
|---|---|---|
| [NetExec](https://github.com/Pennyw0rth/NetExec) | Befehle auf vielen Hosts gleichzeitig, Pass-the-Hash, Modul-System | 🐧 🐍 |
| [Impacket](https://github.com/fortra/impacket) | `psexec.py`, `wmiexec.py`, `smbexec.py`, `secretsdump.py` | 🐧 🐍 |
| [Evil-WinRM](https://github.com/Hackplayers/evil-winrm) | Komfortable WinRM-Shell mit Up-/Download | 🐧 |
| [SharpRDP](https://github.com/0xthirteen/SharpRDP) | Befehle über RDP ausführen, ohne GUI | 🪟 |
| [Ligolo-ng](https://github.com/nicocha30/ligolo-ng) | Tunneling über TUN-Interface, fühlt sich an wie ein VPN | 🐧 🪟 🍎 |
| [Chisel](https://github.com/jpillora/chisel) | TCP/UDP-Tunnel über HTTP, eine Binary | 🐧 🪟 🍎 |
| [proxychains-ng](https://github.com/rofl0r/proxychains-ng) | Leitet Tools durch SOCKS/HTTP-Proxys | 🐧 🍎 |

## 11 · Daten sammeln

Das finden, worum es im Auftrag eigentlich geht.

| Tool | Wofür | Plattform |
|---|---|---|
| [Snaffler](https://github.com/SnaffCon/Snaffler) | Durchsucht Netzwerkfreigaben nach interessanten Dateien | 🪟 |
| [MailSniper](https://github.com/dafthack/MailSniper) | Durchsucht Exchange-Postfächer nach Stichworten | 🪟 |
| [TruffleHog](https://github.com/trufflesecurity/trufflehog) | Secrets in internen Repos und Dateisystemen | 🐧 🪟 🍎 |

## 12 · Command & Control

Die Schaltzentrale für Implants und Operator-Teams.

| Tool | Wofür | Plattform |
|---|---|---|
| [Sliver](https://github.com/BishopFox/sliver) | Open-Source-C2 mit mTLS, WireGuard, HTTP(S) und DNS | 🐧 🪟 🍎 |
| [Mythic](https://github.com/its-a-feature/Mythic) | Modulares C2 mit Web-UI und austauschbaren Agents | 🐧 |
| [Empire](https://github.com/BC-SECURITY/Empire) | Post-Exploitation-Framework mit PowerShell-, C#- und Python-Agents | 🐧 🐍 |
| [Metasploit](https://github.com/rapid7/metasploit-framework) | Exploits, Payloads, Meterpreter, alles in einem | 🐧 🪟 🍎 |

## 13 · Exfiltration

Daten kontrolliert raus. Im Test immer nur Dummy-Daten oder Nachweise!

| Tool | Wofür | Plattform |
|---|---|---|
| [dnscat2](https://github.com/iagox86/dnscat2) | Verschlüsselter Kanal über DNS | 🐧 |
| [Cloakify](https://github.com/TryCatchHCF/Cloakify) | Tarnt Daten als harmlose Textlisten | 🐧 🐍 |
| [rclone](https://github.com/rclone/rclone) | Synchronisiert mit über 70 Cloud-Speichern | 🐧 🪟 🍎 |
| [updog](https://github.com/sc0tfree/updog) | Mini-Webserver mit Upload, Ersatz für `python -m http.server` | 🐧 🐍 |

## 14 · Angriffssimulation

Automatisiert Techniken abspielen, um Erkennung zu testen. Perfekt für Purple Teaming.

| Tool | Wofür | Plattform |
|---|---|---|
| [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Kleine, einzelne Tests pro ATT&CK-Technik | 🐧 🪟 🍎 |
| [Caldera](https://github.com/apache/caldera) | Automatisierte Angreifer-Emulation mit Web-UI | 🐧 🍎 |
| [Infection Monkey](https://github.com/guardicore/monkey) | Simuliert Ausbreitung im Netz und zeigt Schwachstellen | 🐧 🪟 |

## 15 · Labore & Lernen

Sicher üben, bevor es ernst wird.

| Ressource | Was es ist |
|---|---|
| [MITRE ATT&CK](https://attack.mitre.org/) | Die Wissensbasis zu Angreifer-Taktiken und -Techniken |
| [GOAD](https://github.com/Orange-Cyberdefense/GOAD) | Komplettes, absichtlich verwundbares AD-Lab zum Selbsthosten |
| [Hack The Box](https://www.hackthebox.com/) | Maschinen, Pro Labs und Zertifizierungen |
| [TryHackMe](https://tryhackme.com/) | Geführte Lernpfade, ideal für den Einstieg |
| [HackTricks](https://book.hacktricks.wiki/) | Riesiges Nachschlagewerk für Pentest-Techniken |
| [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | Payloads und Bypasses für Web und Infrastruktur |

---

## ⚡ Spickzettel

Meine Standard-Befehle für den Einstieg. `<ziel>` und Co. natürlich ersetzen.

**Schneller Überblick über ein Netz**
```bash
nmap -sn 10.0.0.0/24 -oG - | awk '/Up$/{print $2}' > hosts.txt
nmap -sCV -p- --min-rate 2000 -iL hosts.txt -oA scan
```

**Subdomains → lebende Webserver → Screenshots**
```bash
subfinder -d <domain> -silent | httpx -silent -title -status-code -o web.txt
gowitness scan file -f web.txt
```

**Verzeichnisse fuzzen**
```bash
ffuf -u https://<ziel>/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-words.txt -mc 200,301,302,403
```

**SMB-Zugang im Netz prüfen**
```bash
nxc smb 10.0.0.0/24 -u <user> -p '<passwort>' --shares
```

**Kerberoasting und Hash knacken**
```bash
GetUserSPNs.py <domain>/<user>:'<passwort>' -dc-ip <dc> -request -outputfile kerb.txt
hashcat -m 13100 kerb.txt /usr/share/wordlists/rockyou.txt
```

**Schnell Dateien bereitstellen**
```bash
python3 -m http.server 8000
```

---

<div align="center">

**RedCore** ist Teil von **[SR/CORE](https://www.srcore.de)** · Defensiv-Gegenstück: **[BlueCore](https://github.com/SRC0R3/BlueCore)**

Die gelisteten Tools gehören ihren jeweiligen Entwicklern, Lizenzen siehe dort.
Ideen oder Ergänzungen? Issue oder Pull Request aufmachen.

</div>
