# Tasca 09 - Servidor DNS amb BIND9

**Alumne:** Biel Estruch Jimenez 

**Company/a de transferència:**  Jean Colombo

## Configuració aplicada

Fitxers finals a la carpeta [config](config/):

- **named.conf.options**: recursivitat només per a la xarxa local, reenviadors `8.8.8.8` i `1.1.1.1`, i transferències denegades per defecte.
- **named.conf.local**: zona directa `digicore-09.test` i zona inversa `0.168.192.in-addr.arpa`, les dues primàries (`master`).
- **db.digicore-09.test**: registres SOA, NS, MX (`correu`), A (`ns1`, `dev`, `bd`, `gestio`, `correu`, `client`) i CNAME (`www`, `git`, `intranet`, `mail`).
- **db.192.168.0**: registres PTR de les mateixes màquines.

## Captures

### Adaptadors de la màquina virtual
Adapter 1 en pont i Adapter 2 en host-only.

![Adaptadors](captures/00a-adaptadors.png)

### Adreçament inicial (a casa)
Amb `ip a` i `ip r` es veu la IP que tenia el servidor a casa (192.168.1.32) i la porta d'enllaç 192.168.1.1.

![Adreçament inicial](captures/00b-adrecament.png)

### Nom del servidor
He canviat el nom a `ns1-biel` amb `hostnamectl` i a `/etc/hosts`.

![Hostname](captures/00c-hostname.png)

### Instal·lació de BIND9
`sudo apt install bind9 bind9-utils dnsutils`. Surt la versió BIND 9.20.24.

![Instal·lació](captures/00d-instal-lacio.png)

### Xarxa del servidor (xarxa nova)
Amb `ip -4 -br a` i `ip r` es veu que el servidor té la IP 192.168.0.22 a la enp0s3 i que la porta d'enllaç és la 192.168.0.1.

![Xarxa del servidor](captures/00e-xarxa.png)

### Validacions
`named-checkconf` no dona cap error i `named-checkzone` carrega les dues zones amb el serial 2026120901 i diu OK.

![Validacions](captures/02-validacions.png)

### Estat del servei
El servei `named` surt `active (running)` i al registre es veu que ha carregat les dues zones.

![Estat del servei](captures/01-status-named.png)

### Configurar el DNS al client
Al Zorin he posat el meu servidor com a DNS amb `nmcli`. També es veu la IP del client (192.168.0.23).

![Configuració DNS client](captures/03a-config-dns-client.png)

### DNS del client
Amb `resolvectl status` es veu que el client fa servir el 192.168.0.22 com a DNS i `digicore-09.test` com a domini de cerca.

![DNS del client](captures/03-dns-client.png)

### Consulta externa
`dig @192.168.0.22 www.xtec.cat`. El meu servidor resol un nom d'Internet gràcies als reenviadors. No té el flag `aa` perquè no és el meu domini. Triga només 9 ms i el TTL és 1065 (més baix que l'original) perquè la resposta ja estava guardada a la memòria cau d'una prova anterior.

![Consulta externa](captures/04-consulta-externa.png)

### Registre A
`dig @192.168.0.22 dev.digicore-09.test` → 192.168.0.110. Té el flag `aa` perquè el meu servidor és l'autoritat del domini, i a `SERVER` es veu que ha respost el 192.168.0.22.

![Registre A](captures/05-consulta-A.png)

### Registre CNAME
`dig @192.168.0.22 www.digicore-09.test` → `www` és un àlies de `dev`, i després dona la IP de `dev` (192.168.0.110).

![Registre CNAME](captures/06-consulta-CNAME.png)

### Registre PTR
`dig @192.168.0.22 -x 192.168.0.111` → `bd.digicore-09.test`. Surt de la zona inversa.

![Registre PTR](captures/07-consulta-PTR.png)

### Registre MX
`dig @192.168.0.22 digicore-09.test MX` → `10 correu.digicore-09.test`, i a la secció ADDITIONAL també dona la IP del correu (192.168.0.113).

![Registre MX](captures/08-consulta-MX.png)

### Consulta sense @ i AXFR denegat
Sense `@` respon el `127.0.0.53`, que és el resolutor local del Zorin, i torna el SOA de la meva zona. L'AXFR des del client dona `Transfer failed` perquè el client no està autoritzat.

![Sense @ i AXFR](captures/11-client-sense-arroba-i-axfr-denegat.png)

### Transferència de zona (a classe)
_(pendent: captures 09-transferencia.png i 10-actualitzacio-secundari.png)_

## Configurar el DNS al client

Primer he posat el meu servidor com a DNS del client amb aquesta ordre:

`nmcli dev mod enp0s3 ipv4.dns 192.168.0.22 ipv4.dns-search digicore-09.test ipv4.ignore-auto-dns yes`

Després he mirat amb `resolvectl status` que el DNS fos el 192.168.0.22.

Per provar-ho he fet `dig dev.digicore-09.test`. A la línia `SERVER` surt 192.168.0.22, o sigui que respon el meu servidor.

## Problemes i conclusions

He tingut tres problemes durant la pràctica:

- En canviar el nom a /etc/hosts amb `sed`, em sortia `Not a directory`. Havia posat una barra al final de la ruta (`/etc/hosts/`). La vaig treure i ja va funcionar.
- En canviar d'ordinador, les màquines no arrencaven perquè l'adaptador pont apuntava a la targeta de l'altre PC. El vaig canviar a la d'aquest ordinador. Com que la xarxa era diferent (192.168.0.0/24), vaig haver de canviar les IP a les zones, a l'ACL i a la zona inversa, i pujar el serial. Després, `named-checkzone` donava OK i els `dig` funcionaven.
- Alguns `dig` donaven NXDOMAIN perquè havia escrit malament els noms (`txec` i `wwww`). Quan els vaig escriure bé, va sortir NOERROR.

He après a fer zones directes i inverses, per a què serveix cada registre i que s'ha de pujar el serial a cada canvi. Encara em queda pendent arreglar el netplan, que no s'aplica perquè la MAC ha canviat (ara la IP me la dona el DHCP), i posar la IP real del client a la zona.

## Fonts

- Apunts de DNS de la RA2 (Moodle), `man dig`, `man named-checkconf`, `man named-checkzone`.
- Ubuntu Server Documentation (DNS) i BIND9 Documentation.
