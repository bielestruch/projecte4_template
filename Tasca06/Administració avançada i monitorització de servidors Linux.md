# Administració avançada i monitorització de servidors Linux

## Guia individual: Cockpit

**Autor:** Biel Estruch Jimenez
**Mòdul:** 0227 Serveis en Xarxa · 2n CFGM SMX
**Data:** 03/12/2026
**Eina que m'ha tocat:** Cockpit (port 9090)

---

## 1. Què he fet servir

| Què | Valor |
| --- | --- |
| Servidor | Ubuntu Server 26.04.1 LTS (màquina *Projecte 4*) |
| Programa | VirtualBox |
| RAM i disc | 2 GB de RAM i 25 GB de disc |
| Adaptador 1 | NAT (`enp0s3`, 10.0.2.15), per tenir Internet |
| Adaptador 2 | Host-only (`enp0s8`, **192.168.56.102**), per entrar des del meu PC |
| Navegador | Chrome del PC (Windows) |
| Adreça de Cockpit | `https://192.168.56.102:9090` |

Així tinc la xarxa de la màquina a VirtualBox:

![Adaptador 1 en NAT](img/01-xarxa-adaptador1-nat.jpg)

![Adaptador 2 en host-only](img/02-xarxa-adaptador2-hostonly.jpg)

---

## 2. Comandes de la instal·lació

Primer he entrat com a root amb `sudo -i` per no haver de posar `sudo` a cada comanda.

### 2.1 Posar IP a la targeta host-only

La targeta `enp0s8` no tenia IP, així que li he posat DHCP amb Netplan:

```bash
netplan set ethernets.enp0s8.dhcp4=true
netplan apply
netplan get ethernets.enp0s8
ip -br a
```

Amb `ip -br a` es veu que ja té la IP **192.168.56.102**:

![Netplan i IPs](img/03-netplan-ip-hostonly.jpg)

### 2.2 Instal·lar Cockpit

Cockpit ja està als repositoris d'Ubuntu, així que només cal fer:

```bash
apt update
apt install -y cockpit
```

M'ha instal·lat la versió 360 i també uns quants paquets més que necessita (`cockpit-ws`, `cockpit-bridge`, `cockpit-system`...).

![Instal·lació de Cockpit](img/04-apt-install-cockpit.jpg)

### 2.3 Engegar el servei

```bash
systemctl enable --now cockpit.socket
systemctl status cockpit.socket --no-pager
ss -tln
```

Surt `active (listening)` i amb `ss -tln` es veu que està escoltant pel port **9090**:

![cockpit.socket actiu](img/05-cockpit-socket-actiu.jpg)

### 2.4 Tallafoc

```bash
ufw status
ufw allow 9090/tcp
ufw status
```

El UFW el tenia desactivat, però he afegit la regla igualment per si algun dia l'activo.

![Regla del port 9090](img/06-ufw-port-9090.jpg)

---

## 3. Primer accés des del PC

1. Obro Chrome i poso `https://192.168.56.102:9090`.
2. Surt un avís de "La connexió no és privada" perquè Cockpit fa servir un certificat autosignat. Faig **Configuració avançada → Accedeix a 192.168.56.102**.
3. Entro amb el meu usuari del servidor (`usuari`).

![Login de Cockpit](img/07-login-cockpit.jpg)

Quan entres, et surt la pàgina principal amb l'estat del servidor. Però de primeres estàs en **accés limitat**, que vol dir que només pots mirar, no canviar res:

![Pàgina principal amb accés limitat](img/08-cockpit-visio-general.jpg)

4. Per poder fer canvis, cal clicar **Turn on administrative access** i tornar a posar la contrasenya (és com fer un `sudo`):

![Activar accés administratiu](img/09-acces-administratiu.jpg)

Ara a **Accounts** ja surten els botons per crear grups i usuaris:

![Accounts amb accés administratiu](img/10-comptes.jpg)

---

## 4. Problemes que he tingut

| Problema | Per què passava | Com ho he solucionat |
| --- | --- | --- |
| No podia entrar al servidor des del PC | La màquina només tenia l'adaptador NAT | He apagat la màquina i he afegit l'**Adaptador 2** en host-only |
| La targeta `enp0s8` no tenia IP | En instal·lar Ubuntu només es va configurar `enp0s3` | `netplan set ethernets.enp0s8.dhcp4=true` i `netplan apply` |
| Chrome deia "La connexió no és privada" | El certificat de Cockpit és autosignat | Acceptar l'avís (en una empresa caldria un certificat de veritat) |
| En instal·lar Cockpit també s'ha instal·lat NetworkManager | El porta el paquet `cockpit-networkmanager` | No ha donat problemes amb Netplan. Es podria evitar amb `--no-install-recommends` |
| Accounts i Services es quedaven carregant tota l'estona | Tenia Cockpit obert en dues pestanyes i l'accés administratiu es va quedar a mitges | He tancat la sessió (**Session → Log out**), he deixat només una pestanya i he tornat a entrar |

---

## 5. Com funciona Cockpit

Cockpit és una web per gestionar el servidor Linux des del navegador, sense haver d'anar sempre a la terminal. El que fas a Cockpit canvia el sistema de veritat, igual que si ho fessis amb comandes, perquè treballa directament amb systemd, els logs i els usuaris del sistema.

A més, el servei només s'engega quan algú s'hi connecta (per això s'activa `cockpit.socket` i no el servei directament), així que no gasta recursos si no l'estàs fent servir.

| Apartat | Per a què serveix |
| --- | --- |
| Overview | Veure l'estat del servidor, la CPU i la memòria, i reiniciar o apagar |
| Logs | Mirar els logs del sistema |
| Storage | Veure els discos i les particions |
| Networking | Veure les targetes de xarxa i el trànsit |
| Accounts | Crear, modificar i esborrar usuaris i grups, i canviar contrasenyes |
| Services | Engegar, parar, activar o desactivar serveis |
| Software updates | Actualitzar els paquets |
| Terminal | Una terminal del servidor dins del navegador |

---

## 6. Proves

He provat dues coses de l'apartat **Accounts**: crear un grup, i crear un usuari i ficar-lo al grup. Després ho he comprovat amb la terminal.

### Prova 1: crear el grup `smx`

1. A **Accounts** cliquo **Create new group**.
2. Poso de nom `smx`. L'ID 1002 ja el posa Cockpit sol.
3. Cliquo **Create**.

![Crear el grup smx](img/11-crear-grup-smx.jpg)

El grup surt a la llista, amb l'ID 1002 i de moment sense ningú:

![Grup smx creat](img/12-grup-smx-creat.jpg)

### Prova 2: crear l'usuari `alumne1` i ficar-lo al grup

1. A **Accounts** cliquo **Create new account**.
2. Omplo les dades:

| Camp | Què he posat |
| --- | --- |
| Full name | Alumne SMX |
| User name | alumne1 |
| Home directory | /home/alumne1 (surt sol) |
| Shell | /bin/bash |
| User ID | 1001 |

![Dades de l'usuari alumne1](img/13-crear-usuari-alumne1.jpg)

3. A **Authentication** deixo **Use password**, poso la contrasenya dos cops i marco **Require password change on first login**, perquè l'usuari l'hagi de canviar el primer cop que entri.
4. Cliquo **Create**.

![Contrasenya de l'usuari](img/14-usuari-autenticacio.jpg)

5. Entro a l'usuari **Alumne SMX** i a **Groups** afegeixo `smx`. Es guarda directament (surt un botó **Undo** per si t'equivoques).

![alumne1 dins del grup smx](img/15-alumne1-al-grup-smx.jpg)

### Comprovació amb la terminal

A la **Terminal** de Cockpit he posat:

```bash
id alumne1
getent group smx
ls -ld /home/alumne1
```

Es veu que `alumne1` té l'UID 1001, que està al grup `smx` (1002) i que té la seva carpeta a `/home`:

![Comprovació per terminal](img/16-comprovacio-terminal.jpg)

O sigui, fer-ho amb Cockpit és el mateix que fer `groupadd`, `useradd` i `usermod -aG` per terminal, però amb clics.

---
