<div align="center">

# Fredi Chipa Chavez

### 🛡️ Analista de Ciberseguridad · Blue Team & Red Team

*Detecto, analizo y respondo. Y ataco en el laboratorio para defender mejor.*

![Blue Team](https://img.shields.io/badge/Blue%20Team-SOC%20%7C%20SIEM%20%7C%20NGFW-1F6FEB?style=for-the-badge)
![Red Team](https://img.shields.io/badge/Red%20Team-Pentesting-C8102E?style=for-the-badge)
![Location](https://img.shields.io/badge/Perú-🇵🇪-555?style=for-the-badge)

</div>

---

## 👤 Sobre mí

Me especializo en **seguridad defensiva**: monitoreo con SIEM, ingeniería de detecciones, seguridad perimetral con NGFW y respuesta a incidentes. Lo complemento con **pentesting ofensivo**, porque para escribir buenas detecciones hay que entender cómo piensa y opera un atacante.

Todos mis proyectos son laboratorios reproducibles y documentados: arquitectura, configuración, consultas y evidencias.

> 🇬🇧 **EN —** Cybersecurity analyst focused on **Blue Team** operations (SIEM, detection engineering, NGFW perimeter security, incident response), with hands-on **Red Team** / pentesting skills to think like the adversary. Every project below is a documented, reproducible lab.

---

## ⭐ Proyecto principal

### [🛡️ CENTINELA — SIEM + SOAR con Wazuh, Shuffle y Cloudflare](https://github.com/ch-flcc/centinela-siem-soar)

Defensa en capas para una plataforma web de gestión interna. **Cloudflare** frena lo masivo en el borde, **Wazuh** detecta lo que lo atraviesa (fuerza bruta lenta, login con credenciales robadas, enumeración, FIM, CVE) y **Shuffle** responde solo: bloquea la IP en Cloudflare por API y avisa por Telegram.

- 12 detecciones propias en Wazuh mapeadas a MITRE ATT&CK · workflow SOAR con lista de excepciones · tablero del SOC
- Contención en **segundos**; el proceso por incidente baja de **118 a ~40 min (−66 %)**
- Paneles del SOC sin exposición a internet: HTTPS interno con Let's Encrypt y Cloudflare Access para demos

`Wazuh 4.14` · `Shuffle` · `Cloudflare Tunnel / WAF / Turnstile` · `Docker` · `nginx` · `Debian 13`

---

## 🔵 Blue Team — Defensa

| Proyecto | Qué demuestra | Stack |
|---|---|---|
| **[🛡️ CENTINELA SIEM + SOAR](https://github.com/ch-flcc/centinela-siem-soar)** | Detección y respuesta automática: Wazuh + Shuffle + Cloudflare, con reglas propias, FIM, CVE y bloqueo por API | Wazuh · Shuffle · Cloudflare · Docker |
| **[🔐 Splunk SIEM](https://github.com/ch-flcc/splunk-siem-project)** | Ingesta de logs Linux, 6 detecciones SPL mapeadas a **MITRE ATT&CK**, dashboard en tiempo real y alerta de fuerza bruta SSH por correo, con mini playbook de respuesta | Splunk · SPL · Linux · SNMP |
| **[🛡️ FortiGate Hub-and-Spoke](https://github.com/ch-flcc/FORTIGATE-UTM)** | Perímetro centralizado para 3 sedes: NAT, **UTM** (AV, Web Filter, App Control), **VPN SSL** con split tunneling y configuración CLI completa | FortiOS 7 · GNS3 · NGFW |

## 🔴 Red Team — Ofensiva

| Proyecto | Qué demuestra | Stack |
|---|---|---|
| **[🐧 Debian Pentesting Lab](https://github.com/ch-flcc/Guia-Instalacion-Debian-Pentesting)** | Estación de pentesting propia sobre Debian 13 con un instalador por categorías: recon, web, passwords, wireless y tráfico | Debian · Python · Nmap · SQLmap · Hydra |

---

## 🧰 Stack

**Defensa / SOC**

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Fortinet](https://img.shields.io/badge/FortiGate-EE3124?style=flat-square&logo=fortinet&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-C8102E?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-3BB0E0?style=flat-square)
![Shuffle](https://img.shields.io/badge/Shuffle%20SOAR-FF6A00?style=flat-square)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

**Ofensiva / Pentesting**

![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![SQLmap](https://img.shields.io/badge/SQLmap-333?style=flat-square)
![Hydra](https://img.shields.io/badge/Hydra-333?style=flat-square)
![Hashcat](https://img.shields.io/badge/Hashcat-333?style=flat-square)

**Infraestructura y automatización**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GNS3](https://img.shields.io/badge/GNS3-2B6CB0?style=flat-square)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white)

---

## 🎯 Enfoque actual

- 🔵 Ingeniería de detecciones (SPL / reglas) mapeadas a MITRE ATT&CK
- 🔵 SIEM + SOAR open source: **Wazuh** y **Shuffle**, con respuesta automática
- 🔴 Practicar técnicas ofensivas en laboratorio y convertirlas en detecciones (purple team)

---

<div align="center">
<sub>Todos los proyectos se desarrollan en laboratorios controlados y con fines éticos.</sub>
</div>
