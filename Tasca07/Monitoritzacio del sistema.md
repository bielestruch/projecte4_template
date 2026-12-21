# Tasca 07: Monitorització del sistema

Primer he instal·lat els programes que necessitava:

```bash
apt update
apt install -y htop btop ncdu sysstat lshw dmidecode
```

Alguns ja els tenia. Els nous han estat `btop` i `ncdu`.

![Instal·lació](img/00-instal-eines.jpg)

---

## Part 1. Eines de monitoratge

### 1.1 Informació del maquinari

dmidecode mostra la informació de la BIOS i del sistema:

```bash
dmidecode -t system -t bios | head -n 45
```

Posa que el fabricant és innotek GmbH i el producte VirtualBox, així que es veu que és una màquina virtual.

![dmidecode](img/01-dmidecode.jpg)

lshw fa una llista de tot el maquinari:

```bash
lshw -short | head -n 40
```

Es veu el processador (AMD Ryzen 7 5800X), els 4 GB de RAM, el disc de 26 GB i les dues targetes de xarxa (`enp0s3` i `enp0s8`).

![lshw](img/02-lshw.jpg)

lscpu mostra el processador:

```bash
lscpu
```

La màquina té 1 CPU de 64 bits.

![lscpu](img/03-lscpu.jpg)

### 1.2 top i htop

top ensenya la CPU, la memòria i els processos que s'estan executant.

![top](img/04-top.jpg)

htop fa el mateix, però amb colors i barres i és més fàcil de llegir. A baix té els botons F1-F10.

![htop](img/05-htop.jpg)

### 1.3 free i vmstat

```bash
free -h
vmstat 1 5
```

- free -h: tinc 3,3 GB de RAM, en faig servir 493 MB i en queden 2,8 GB lliures. La swap és 0 perquè no en tinc.
- vmstat 1 5: fa 5 mostres, una cada segon, de la memòria, la swap, el disc i la CPU. La CPU està gairebé sempre lliure (`id` 100).

La diferència és que `free` només mira la memòria en aquell moment, i `vmstat` mira més coses i va repetint.

![free i vmstat](img/06-free-vmstat.jpg)

### 1.4 btop

```bash
btop
```

btop és el més complet. En una pantalla ensenya la CPU, la memòria, els discos, la xarxa i els processos, tot amb gràfics. Amb `top` i `htop` no es veu la xarxa ni els discos.

![btop](img/07-btop.jpg)

### 1.5 Monitoratge a Cockpit

Obro `https://192.168.56.103:9090` al navegador. Surt l'avís del certificat i després el login:

![Avís de certificat](img/19-avis-certificat.png)

![Login de Cockpit](img/20-login-cockpit.png)

A Visión global es veu l'estat del servidor, la CPU i la memòria:

![Cockpit](img/21-cockpit-visio-global.png)

A Ver métricas e histórico surten la CPU, la memòria, els discos i la xarxa:

![Mètriques](img/22-cockpit-metriques.png)

Per veure l'historial demana instal·lar PCP, i jo no l'he instal·lat.

| | Comandes | Cockpit |
| --- | --- | --- |
| On | A la terminal | Al navegador des d'un altre PC |
| Fàcil | Cal saber les comandes | Tot amb clics |
| Detall | Molt | Menys, més resumit |

### 1.6 Xarxa

```bash
ip addr
```

| Targeta | IP | Per a què |
| --- | --- | --- |
| `lo` | 127.0.0.1 | El mateix equip |
| `enp0s3` | 192.168.0.23 | Internet |
| `enp0s8` | 192.168.56.103 | Entrar des del meu PC |

![ip addr](img/08-ip-addr.jpg)

### 1.7 Ports oberts

```bash
ss -tulpn
```

![ss -tulpn](img/09-ss-ports.jpg)

```bash
ss -s
ss -tan
```

![ss -tan](img/10-ss-connexions.jpg)

| Port | Servei |
| --- | --- |
| 22 | SSH |
| 53 | DNS (el Bind de la tasca 9) |
| 953 | Control del Bind |
| 9090 | Cockpit |
| 323 | Hora (chrony) |
| 68 | DHCP |

Quan ho he mirat no hi havia cap connexió feta (`estab 0`).

---

## Part 2. Disc

### 2.1 Espai del disc

```bash
df -h
du -sh /var/log
```

El disc `/dev/sda2` té 25 GB i n'estic fent servir 3,3 GB (un 15 %). La carpeta `/var/log` ocupa 58 MB.

![df i du](img/11-df-du.jpg)

### 2.2 ncdu

```bash
ncdu /var
```

ncdu ordena les carpetes de la que ocupa més a la que menys. Amb les fletxes pots entrar a cada carpeta. La que més ocupa és /var/lib (401 MB).

![ncdu](img/12-ncdu.jpg)

### 2.3 iostat

```bash
iostat -xz 1 3
```

He posat `1 3` perquè faci 3 mostres i pari sol.

| Dada | Valor | Què és |
| --- | --- | --- |
| r/s | 13,15 | Lectures per segon |
| w/s | 3,93 | Escriptures per segon |
| rkB/s | 774 | KB llegits per segon |
| wkB/s | 380 | KB escrits per segon |
| await | 1-2 ms | Temps d'espera |
| %util | 0,88 % | Com d'ocupat està el disc |

El disc gairebé no treballa, així que va bé.

![iostat](img/13-iostat.jpg)

---

## Part 3. Logs

### 3.1 journalctl

```bash
journalctl --no-pager -n 25
```

Mostra els últims 25 missatges del sistema.

![journalctl](img/14-journalctl.jpg)

### 3.2 Logs de SSH i en directe

```bash
journalctl -u ssh --no-pager -n 10
journalctl -f
```

Al principi el de SSH surt buit ("No entries") perquè ningú s'hi havia connectat. Després deixo `journalctl -f` obert per veure els missatges en directe.

![journalctl -u ssh i -f](img/16-journalctl-ssh-f.jpg)

### 3.3 SSH fallit

Des del meu PC amb Windows he intentat entrar amb un usuari que no existeix:

```powershell
ssh usuarifals@192.168.56.103
```

![SSH des de Windows](img/17a-ssh-fallit-windows.png)

Al `journalctl -f` han sortit aquestes línies:

```
Invalid user usuarifals from 192.168.56.1 port 60352
Failed password for invalid user usuarifals from 192.168.56.1 port 60352 ssh2
```

Es veu el nom de l'usuari, la IP del meu PC (192.168.56.1) i que la contrasenya ha fallat.

![SSH fallit al log](img/17b-journalctl-f-ssh-fallit.jpg)

### 3.4 Només errors

```bash
journalctl -p err -b --no-pager
```

Surten errors de VirtualBox (`vboxsf`, `vmwgfx`) i un de la xarxa en arrencar. Cap d'ells fa que el servidor deixi de funcionar.

![Errors](img/15-journalctl-err.jpg)

### 3.5 Logs a Cockpit

A Registros pots filtrar per data, per prioritat, per servei o per text.

Amb Error y superior surten els mateixos errors que amb `journalctl -p err`:

![Errors a Cockpit](img/23-cockpit-registres-errors.png)

Si escric `usuarifals` al filtre, surten tots els intents fallits de SSH:

![Intents fallits a Cockpit](img/24-cockpit-registres-usuarifals.png)

A Cockpit l'hora surt una hora més tard perquè el servidor està en hora UTC.

---

## Part 4. Cron

He fet que cada dia a les 20:00 s'actualitzi el sistema:

```bash
(crontab -l 2>/dev/null; echo "0 20 * * * apt update && apt upgrade -y") | crontab -
crontab -l
```

Aquesta comanda afegeix la línia al crontab de root sense obrir l'editor. És el mateix que fer-ho amb `sudo crontab -e`.

`0 20 * * *` vol dir: al minut 0, a les 20 h, tots els dies, tots els mesos i tots els dies de la setmana.

Amb `crontab -l` comprovo que s'ha guardat:

![crontab](img/18-crontab.jpg)


## Ús d'IA

He fet aquesta he utilitzat la IA per arreglar algun error
