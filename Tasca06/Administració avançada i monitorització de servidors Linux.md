# Administració avançada i monitorització de servidors Linux

## Guia individual: Cockpit

Autor: Biel Estruch Jimenez

Eina que m'ha tocat: Cockpit (port 9090)

---

Així tinc la xarxa de la màquina a VirtualBox:

![Adaptador 1 en NAT](img/01-xarxa-adaptador1-nat.jpg)

![Adaptador 2 en host-only](img/02-xarxa-adaptador2-hostonly.jpg)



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

Amb `ip -br a` es veu que ja té la IP 192.168.56.102:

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

Surt `active (listening)` i amb `ss -tln` es veu que està escoltant pel port 9090:

![cockpit.socket actiu](img/05-cockpit-socket-actiu.jpg)

### 2.4 Tallafoc

```bash
ufw status
ufw allow 9090/tcp
ufw status
```

El UFW el tenia desactivat, però he afegit la regla igualment per si algun dia l'activo.

![Regla del port 9090](img/06-ufw-port-9090.jpg)



## 3. Primer accés des del PC

1. Obro Chrome i poso `https://192.168.56.102:9090`.
2. Surt un avís de "La connexió no és privada" perquè Cockpit fa servir un certificat autosignat. Faig Configuració avançada → Accedeix a 192.168.56.102.
3. Entro amb el meu usuari del servidor (`usuari`).

![Login de Cockpit](img/07-login-cockpit.jpg)

Quan entres, et surt la pàgina principal amb l'estat del servidor. Però de primeres estàs en accés limitat, que vol dir que només pots mirar, no canviar res:

![Pàgina principal amb accés limitat](img/08-cockpit-visio-general.jpg)

4. Per poder fer canvis, cal clicar Turn on administrative access i tornar a posar la contrasenya (és com fer un `sudo`):

![Activar accés administratiu](img/09-acces-administratiu.jpg)

Ara a Accounts ja surten els botons per crear grups i usuaris:

![Accounts amb accés administratiu](img/10-comptes.jpg)



## 4. Problemes que he tingut

- No podia entrar al servidor perquè només tenia NAT. He afegit un segon adaptador.
- La targeta enp0s8 no tenia IP. L'he configurat amb Netplan.
- Chrome deia que la connexió no era privada. He acceptat l'avís i he continuat.
- Accounts i Services no carregaven. He tancat la sessió i he tornat a entrar.



## 5. Com funciona Cockpit

Cockpit és una eina que permet controlar un servidor Linux des del navegador, sense haver d'utilitzar sempre la terminal. Des d'allà pots veure com està el servidor i fer diferents canvis.

També permet gestionar coses del sistema, com els usuaris, els discos, la xarxa i els serveis.

- Overview: Serveix per veure l'estat del servidor, la CPU i la memòria.
- Logs: Serveix per veure els errors i registres del sistema.
- Storage: Serveix per veure els discos i les particions.
- Networking: Serveix per veure i configurar la xarxa.
- Accounts: Serveix per crear i gestionar usuaris.
- Services: Serveix per iniciar i aturar serveis.
- Software updates: Serveix per actualitzar el sistema.
- Terminal: Serveix per utilitzar la terminal des del navegador.



## 6. Proves

He provat dues coses de l'apartat **Accounts**: crear un grup, i crear un usuari i ficar-lo al grup. Després ho he comprovat amb la terminal.

### Prova 1: crear el grup `smx`

1. A Accounts cliquo Create new group.
2. Poso de nom `smx`. L'ID 1002 ja el posa Cockpit sol.
3. Cliquo Create.

![Crear el grup smx](img/11-crear-grup-smx.jpg)

El grup surt a la llista, amb l'ID 1002 i de moment sense ningú:

![Grup smx creat](img/12-grup-smx-creat.jpg)

### Prova 2: crear l'usuari `alumne1` i ficar-lo al grup

1. A Accounts cliquo Create new account.
2. Omplo les dades:

Dades de l'usuari que he creat:
- Full name: Alumne SMX
- User name: alumne1
- Home directory: /home/alumne1
- Shell: /bin/bash
- User ID: 1001

![Dades de l'usuari alumne1](img/13-crear-usuari-alumne1.jpg)

3. A Authentication deixo Use password, poso la contrasenya dos cops i marco Require password change on first login, perquè l'usuari l'hagi de canviar el primer cop que entri.
4. Cliquo Create.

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


