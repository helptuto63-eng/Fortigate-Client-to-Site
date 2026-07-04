# 10 — Fortigate VPN Client-to-Site (Dialup IPSec + Xauth)

> **Laboratorio de Redes y VPN** | PNetLab + FortiOS 7.0.3 + Kali Linux
> 📌 Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026

---

## Índice

1. [Objetivo del laboratorio](#1-objetivo-del-laboratorio)
2. [Objetivo de la VPN](#2-objetivo-de-la-vpn)
3. [Conceptos clave](#3-conceptos-clave)
4. [Parámetros de configuración](#4-parámetros-de-configuración)
5. [Documentación de la red](#5-documentación-de-la-red)
6. [Scripts de configuración](#6-scripts-de-configuración)
7. [Configuración del cliente Kali Linux](#7-configuración-del-cliente-kali-linux)
8. [Verificación y funcionamiento](#8-verificación-y-funcionamiento)
9. [Capturas de pantalla](#9-capturas-de-pantalla)
10. [Archivos del repositorio](#10-archivos-del-repositorio)

---

## 1. Objetivo del laboratorio

Demostrar la implementación de una **VPN Client-to-Site en FortiGate** usando **IPSec Dialup con IKEv1 en modo agresivo** y **Xauth** (Extended Authentication). FortiGate asigna automáticamente una IP al cliente mediante **mode-cfg**. Kali Linux actúa como cliente usando **StrongSwan**.

A diferencia de la VPN Site-to-Site (práctica 09), aquí un **usuario individual** se autentica con usuario/contraseña (Xauth) sobre la pre-shared key, y recibe una IP dinámica de la red corporativa.

---

## 2. Objetivo de la VPN

| Campo | Detalle |
|-------|---------|
| **Tipo** | Client-to-Site (usuario remoto) |
| **Producto** | FortiGate VM — FortiOS 7.0.3 |
| **Modo** | IPSec Dialup (type dynamic) |
| **IKE** | IKEv1 Modo Agresivo |
| **Autenticación adicional** | Xauth (usuario + contraseña) |
| **Asignación IP** | mode-cfg (automática desde rango) |
| **Cliente** | Kali Linux — StrongSwan |
| **Pool clientes** | 172.20.31.100 – 172.20.31.150 |

---

## 3. Conceptos clave

### FortiGate Site-to-Site vs Client-to-Site

| Aspecto | Site-to-Site | Client-to-Site (Dialup) |
|---------|-------------|------------------------|
| Phase1 type | static | **dynamic** |
| Modo IKE | Main | **Aggressive** |
| Peer conocido | Sí (IP fija) | No (IP variable) |
| Autenticación | PSK solo | PSK + **Xauth** |
| IP cliente | Propia | **Asignada por mode-cfg** |
| Usuarios | N/A | `config user local` |

### ¿Qué es Xauth?

Xauth (Extended Authentication) agrega una capa de autenticación usuario/contraseña **después** de la negociación IPSec IKEv1. Esto permite tener:

```
Capa 1: IPSec IKEv1 Agresivo
  └── Pre-shared key C1sc0VPN123!
       (todos los clientes comparten la misma PSK)

Capa 2: Xauth
  └── usuario: vpnuser / contraseña: cisco123
       (autenticación individual por usuario)
```

### ¿Qué es mode-cfg?

mode-cfg (Configuration Method) permite que FortiGate asigne automáticamente parámetros de red al cliente:

```
FortiGate → Cliente:
  ✅ Dirección IP del cliente (172.20.31.100)
  ✅ Máscara de red
  ✅ DNS (opcional)
  ✅ Gateway (opcional)
```

### Flujo de conexión

```
Kali Linux                              FortiGate
    │                                        │
    │── IKEv1 Aggressive Mode ─────────────>│  PSK C1sc0VPN123!
    │<──────────────────────────────────────│
    │       Canal IKE establecido           │
    │                                        │
    │── Xauth Request ─────────────────────>│  vpnuser / cisco123
    │<── Xauth Accept ──────────────────────│
    │       Usuario autenticado             │
    │                                        │
    │── mode-cfg Request ───────────────────>│
    │<── mode-cfg Reply (IP: .100) ──────────│
    │       IP asignada al cliente          │
    │                                        │
    │══ Tráfico cifrado hacia LAN Corp ══════│
```

---

## 4. Parámetros de configuración

### Phase 1 — IPSec Dialup

| Parámetro | Valor |
|-----------|-------|
| Type | **dynamic** |
| Interface | port1 |
| IKE Version | 1 |
| Modo | **aggressive** |
| Peertype | any |
| Proposal | des-sha256 |
| Grupo DH | 14 |
| PSK | `C1sc0VPN123!` |
| xauthtype | auto |
| authusrgrp | VPN_USERS |
| mode-cfg | enable |
| assign-ip | enable |
| IP Start | 172.20.31.100 |
| IP End | 172.20.31.150 |
| Netmask | 255.255.255.0 |

### Usuario Xauth

| Parámetro | Valor |
|-----------|-------|
| Username | `vpnuser` |
| Password | `cisco123` |
| Grupo | `VPN_USERS` |

### Phase 2

| Parámetro | Valor |
|-----------|-------|
| Phase1 | VPN-DIALUP |
| Proposal | des-sha256 |
| Grupo DH | 14 |

### Políticas de Firewall

| # | Src Intf | Dst Intf | Acción |
|---|----------|----------|--------|
| 1 | port2 (LAN) | VPN-DIALUP | accept |
| 2 | VPN-DIALUP | port2 (LAN) | accept |

---

## 5. Documentación de la red

### Topología

```
  Kali Linux                   ISP                    FortiGate          LAN Corp
  eth0:               ┌──────────────┐            ┌──────────────┐    ┌──────────┐
  20.23.20.2/30       │              │            │  FortiGate   │    │  SW-A    │
       │              │    ISP       │ e0/0─port1 │ Concentrador │────│          │
       │──────────────│              │────────────│port1:20.23.13.1│  └────┬─────┘
                e0/1  │              │            │port2:.31.1/24│        │
             20.23.20.1│              │            │Xauth+modecfg │      VPC-A
                      └──────────────┘            └──────────────┘   172.20.31.10

   ◄═══ IKEv1 Aggressive + Xauth (UDP 500) ═══►
   ◄═══════ IPSec ESP (cifrado AES) ═══════════►

   IP asignada a Kali: 172.20.31.100
   (desde rango 172.20.31.100 – 172.20.31.150)
```

### Tabla de direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Máscara | Descripción |
|-------------|----------|-------------|---------|-------------|
| FortiGate | port1 | 20.23.13.1 | /30 | WAN hacia ISP |
| FortiGate | port2 | 172.20.31.1 | /24 | LAN corporativa |
| ISP | e0/0 | 20.23.13.2 | /30 | Enlace hacia FGT |
| ISP | e0/1 | 20.23.20.1 | /30 | Enlace hacia Kali |
| Kali Linux | eth0 | 20.23.20.2 | /30 | WAN cliente |
| Kali VPN | — | 172.20.31.100 | /24 | IP asignada por mode-cfg |
| VPC-A | eth0 | 172.20.31.10 | /24 | Host LAN corporativa |

---

## 6. Scripts de configuración

### 6.1 ISP (Cisco IOSv)

```bash
enable
configure terminal
hostname ISP
interface ethernet0/0
 ip address 20.23.13.2 255.255.255.252
 no shutdown
interface ethernet0/1
 ip address 20.23.20.1 255.255.255.252
 no shutdown
end
write memory
```

### 6.2 FortiGate — CLI completo

```bash
# Hostname
config system global
    set hostname FGT
end

# Interfaces
config system interface
    edit port1
        set mode static
        set ip 20.23.13.1 255.255.255.252
        set allowaccess ping
        set role wan
    next
    edit port2
        set mode static
        set ip 172.20.31.1 255.255.255.0
        set allowaccess ping
        set role lan
    next
end

# Ruta default
config router static
    edit 1
        set gateway 20.23.13.2
        set device port1
    next
end

# Usuario Xauth
config user local
    edit "vpnuser"
        set type password
        set passwd cisco123
    next
end

config user group
    edit "VPN_USERS"
        set member "vpnuser"
    next
end

# Phase 1 — Dialup IKEv1 Agresivo
config vpn ipsec phase1-interface
    edit "VPN-DIALUP"
        set type dynamic
        set interface port1
        set ike-version 1
        set peertype any
        set net-device enable
        set proposal des-sha256
        set dhgrp 14
        set psksecret C1sc0VPN123!
        set xauthtype auto
        set authusrgrp "VPN_USERS"
        set mode aggressive
        set mode-cfg enable
        set assign-ip enable
        set assign-ip-from range
        set ipv4-start-ip 172.20.31.100
        set ipv4-end-ip 172.20.31.150
        set ipv4-netmask 255.255.255.0
    next
end

# Phase 2
config vpn ipsec phase2-interface
    edit "VPN-DIALUP-P2"
        set phase1name "VPN-DIALUP"
        set proposal des-sha256
        set dhgrp 14
    next
end

# Políticas de Firewall
config firewall policy
    edit 1
        set name "LAN-to-VPN"
        set srcintf port2
        set dstintf "VPN-DIALUP"
        set srcaddr all
        set dstaddr all
        set action accept
        set schedule always
        set service ALL
    next
    edit 2
        set name "VPN-to-LAN"
        set srcintf "VPN-DIALUP"
        set dstintf port2
        set srcaddr all
        set dstaddr all
        set action accept
        set schedule always
        set service ALL
    next
end
```

---

## 7. Configuración del cliente Kali Linux

### /etc/ipsec.conf

```
config setup
    charondebug="ike 2, knl 2, cfg 2"
    uniqueids=no

conn FGT-DIALUP
    authby=secret
    auto=add
    keyexchange=ikev1
    aggressive=yes
    type=tunnel
    left=20.23.20.2
    leftid=kali-client
    right=20.23.13.1
    rightid=%any
    ike=des-sha256-modp2048!
    esp=des-sha256!
    leftauth=psk
    rightauth=psk
    leftauth2=xauth
    xauth_identity=vpnuser
    leftsourceip=%config
```

### /etc/ipsec.secrets

```
20.23.20.2 20.23.13.1 : PSK "C1sc0VPN123!"
vpnuser : XAUTH "cisco123"
```

### Comandos para levantar el túnel

```bash
# Configurar red
sudo ip addr add 20.23.20.2/30 dev eth0
sudo ip link set eth0 up
sudo ip route add default via 20.23.20.1

# Levantar VPN
sudo ipsec restart
sudo ipsec up FGT-DIALUP
```

---

## 8. Verificación y funcionamiento

```bash
# FortiGate — Ver túnel activo
get vpn ipsec tunnel summary

# FortiGate — Ver detalle con algoritmos
get vpn ipsec tunnel details

# FortiGate — Ver sesión IKE con Xauth
diagnose vpn ike gateway list

# Kali — Ver estado de la conexión
sudo ipsec status

# Kali — Ping al gateway
ping 20.23.13.1 -c 4

# Kali — Ping a LAN corporativa
ping 172.20.31.1 -c 4
ping 172.20.31.10 -c 4
```

### Salida esperada — get vpn ipsec tunnel summary

```
'VPN-DIALUP_0' 20.23.20.2:0  selectors(total,up): 1/1
  rx(pkt,err): 4/0  tx(pkt,err): 4/0
```

### Salida esperada — get vpn ipsec tunnel details

```
gateway
  name: 'VPN-DIALUP'
  local-gateway: 20.23.13.1:0 (static)
  remote-gateway: 20.23.20.2:0 (dynamic)
  mode: ike-v1
  rx  packets: 10  bytes: 1024  errors: 0
  tx  packets: 10  bytes: 1024  errors: 0
```

### Salida esperada — sudo ipsec status (Kali)

```
Security Associations (1 up, 0 connecting):
   FGT-DIALUP[1]: ESTABLISHED 00:02:15
```

---

## 9. Capturas de pantalla

### 9.1 Topología en PNetLab
```
[CAPTURA 1] — FortiGate, ISP, Kali Linux, SW-A, VPC-A activos.
```
### 9.2 FortiGate — Phase1 Dialup configurada
```
[CAPTURA 2] — FGT# show vpn ipsec phase1-interface
type=dynamic, mode=aggressive, xauthtype=auto, mode-cfg=enable.
```
### 9.3 FortiGate — Usuario Xauth
```
[CAPTURA 3] — FGT# show user local
Usuario vpnuser en grupo VPN_USERS.
```
### 9.4 Kali — sudo ipsec up FGT-DIALUP
```
[CAPTURA 4] — Terminal Kali mostrando negociación IKEv1 agresivo exitosa
con selected proposal: IKE:DES_CBC/HMAC_SHA2_256/MODP_2048.
```
### 9.5 FortiGate — get vpn ipsec tunnel summary
```
[CAPTURA 5] — Túnel VPN-DIALUP activo con selector 1/1 UP.
```
### 9.6 FortiGate — get vpn ipsec tunnel details
```
[CAPTURA 6] — Detalle del túnel con remote-gateway dinámico (Kali) y contadores rx/tx.
```
### 9.7 Kali — Ping al gateway FortiGate
```
[CAPTURA 7] — ping 20.23.13.1 desde Kali confirmando conectividad básica.
```

---

## 10. Archivos del repositorio

```
20231310_Fortigate-Client-to-Site/
├── README.md
├── 20231310_Fortigate-Client-to-Site_Documentacion.pdf
├── capturas/
│   ├── 01_topologia_pnetlab.png
│   ├── 02_fgt_phase1_dialup.png
│   ├── 03_fgt_usuario_xauth.png
│   ├── 04_kali_ipsec_up.png
│   ├── 05_fgt_tunnel_summary.png
│   ├── 06_fgt_tunnel_details.png
│   └── 07_kali_ping_gateway.png
└── scripts/
    ├── 20231310_Fortigate-Client-to-Site_FGT.txt
    ├── 20231310_Fortigate-Client-to-Site_ISP.txt
    ├── 20231310_Fortigate-Client-to-Site_Kali-ipsec.conf
    └── 20231310_Fortigate-Client-to-Site_Kali-ipsec.secrets
```

---

> 📹 **Video:** Ver `links.txt`
> 📄 **PDF:** `20231310_Fortigate-Client-to-Site_Documentacion.pdf`

*Matrícula: 20231310 — Eliezer Junior Genao — ITLA 2026*
# Fortigate-Client-to-Site
