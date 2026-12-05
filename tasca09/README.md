# Tasca 09 - Instal·lant un servidor de noms (DNS amb BIND9)

**Alumne:** Biel Estruch Jimenez
**Curs:** 2n SMX - M0227 Serveis en Xarxa (RA2)
**Equip del Projecte Intermodular:** _(nom de l'equip)_
**Company/a de la transferència de zona:** _(nom)_ - domini `digicore-XX.test` - IP `192.168.1.XX`
**Data:** _(data)_

---

## 1. Què s'havia de fer

L'empresa Digicore accedeix als seus servidors posant les IP directament, i això és molt incòmode. Per això ens han demanat que muntem un servidor DNS intern perquè puguin posar noms (per exemple `dev.digicore-09.test`) en lloc d'IP.

El que he fet és:

- Instal·lar **BIND9** en un Ubuntu Server.
- Crear una **zona directa** (nom → IP) i una **zona inversa** (IP → nom) per al meu domini `digicore-09.test` (el 09 és el meu número de llista).
- Configurar **reenviadors** perquè el servidor també resolgui noms d'Internet.
- Configurar el client Zorin perquè utilitzi el meu DNS i fer les proves amb `dig`.
- _(A classe)_ Fer la transferència de zona amb un company/a: jo seré secundari de la seva zona i ell/a de la meva.

---

## 2. Xarxa que he fet servir

Ho he fet a casa, amb VirtualBox. La màquina servidor té dos adaptadors: un en **pont** (per comunicar-se amb el client i els companys) i un en **host-only** (per administrar-la des del meu PC).

| Màquina | Interfície | IP | Porta d'enllaç | DNS |
|---|---|---|---|---|
| Servidor `ns1-biel` (Ubuntu Server) | enp0s3 (pont) | 192.168.1.32/24 | 192.168.1.1 | 127.0.0.1 (ell mateix) |
| Servidor `ns1-biel` | enp0s8 (host-only) | 192.168.56.102/24 | - | - |
| Client Zorin | enp0s3 (pont) | 192.168.1.33/24 | 192.168.1.1 | 192.168.1.32 (el meu servidor) |
| Client Zorin | enp0s8 (NAT) | 10.0.2.15/24 | - | cap |

> A classe la xarxa en pont serà una altra, i llavors hauré de canviar les IP per les que digui el professor.

**Domini:** `digicore-09.test`

**Registres que he creat a la zona:**

| Nom | Tipus | Apunta a | Per a què és |
|---|---|---|---|
| ns1 | A | 192.168.1.32 | El servidor DNS |
| dev | A | 192.168.1.110 | Servidor de desenvolupament |
| bd | A | 192.168.1.111 | Base de dades |
| gestio | A | 192.168.1.112 | Eines de gestió |
| correu | A | 192.168.1.113 | Servidor de correu |
| client | A | 192.168.1.50 | El client |
| www, git | CNAME | dev | Àlies del servidor de desenvolupament |
| intranet | CNAME | gestio | Àlies de gestió |
| mail | CNAME | correu | Àlies del correu |
| @ | MX 10 | correu | El correu del domini |

---

## 3. Preparació de la màquina virtual

Primer he comprovat que el servidor té l'**Adapter 1 en Bridged Adapter** (pont) i l'**Adapter 2 en Host-only Adapter**. També té 4 GB de RAM.

![Adaptadors de xarxa de la màquina virtual](captures/00a-adaptadors.png)

Després he mirat quina IP tenia amb `ip a` i la porta d'enllaç amb `ip r`. Es veu que la enp0s3 tenia la 192.168.1.32 per DHCP, la enp0s8 la 192.168.56.102 i que la porta d'enllaç és la 192.168.1.1. Ho he apuntat abans de tocar res.

![ip a i ip r abans de configurar](captures/00b-adrecament.png)

He canviat el nom del servidor a **ns1-biel** amb `hostnamectl set-hostname ns1-biel` i també l'he canviat a l'arxiu `/etc/hosts`. Aquí es veu que el nom ja ha canviat:

![Canvi de nom del servidor](captures/00c-hostname.png)

---

## 4. Instal·lació de BIND9

He instal·lat els paquets amb:

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils dnsutils openssh-server
named -v
```

- `bind9` és el servidor DNS.
- `bind9-utils` porta les eines per comprovar la configuració (`named-checkconf` i `named-checkzone`).
- `dnsutils` porta l'eina `dig` per fer les consultes.
- `openssh-server` és per poder entrar per SSH.

Al final de la instal·lació es veu la versió **BIND 9.20.24**:

![Instal·lació de BIND9](captures/00d-instal-lacio.png)

---

## 5. IP fixa al servidor

Un servidor DNS ha de tenir sempre la mateixa IP, perquè si no els clients no el trobarien. Per això he posat la IP fixa amb netplan, al fitxer `/etc/netplan/99-tasca09.yaml`:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.1.32/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [127.0.0.1]
        search: [digicore-09.test]
```

Com a DNS he posat `127.0.0.1`, que vol dir que el servidor es pregunta a si mateix. Després he fet `sudo netplan apply` i he comprovat que la IP ja és fixa (ara surt `proto static`):

![IP fixa amb netplan](captures/00e-netplan.png)

---

## 6. Configuració de BIND9

Abans de canviar res he fet una còpia dels fitxers originals:

```bash
sudo cp /etc/bind/named.conf.options /etc/bind/named.conf.options.bak
sudo cp /etc/bind/named.conf.local /etc/bind/named.conf.local.bak
sudo mkdir -p /etc/bind/zones
```

Les còpies finals dels fitxers estan a la carpeta [config](config/).

### 6.1 named.conf.options

Aquí hi ha les opcions generals del servidor:

```
acl "xarxa_local" {
    127.0.0.0/8;
    192.168.1.0/24;      // xarxa en pont
    192.168.56.0/24;     // xarxa host-only
};

options {
    directory "/var/cache/bind";
    listen-on { any; };
    listen-on-v6 { none; };

    recursion yes;
    allow-recursion { xarxa_local; };
    allow-query { xarxa_local; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    forward only;

    allow-transfer { none; };
    dnssec-validation no;
};
```

- **acl "xarxa_local"**: és una llista amb les xarxes que poden fer servir el servidor.
- **recursion yes** + **allow-recursion**: el servidor busca noms d'Internet, però només per als equips de la meva xarxa. Així no el pot fer servir qualsevol.
- **forwarders**: quan algú pregunta un nom que no és meu (per exemple `www.xtec.cat`), el servidor el pregunta a 8.8.8.8 o 1.1.1.1 i es guarda la resposta a la memòria cau.
- **allow-transfer { none; }**: per defecte no deixo que ningú es copiï les zones. Ho autoritzaré només al company/a.
- **dnssec-validation no**: com que el domini `.test` és de proves, he tret la validació DNSSEC.

### 6.2 named.conf.local

Aquí es declaren les zones:

```
zone "digicore-09.test" {
    type master;
    file "/etc/bind/zones/db.digicore-09.test";
};

zone "1.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.1";
};
```

- La primera és la **zona directa**, la del meu domini.
- La segona és la **zona inversa**. El nom va al revés (`1.168.192`) perquè les zones inverses s'escriuen així, i s'acaben amb `.in-addr.arpa`.
- Les dues són `master` perquè el meu servidor és el **primari**.

### 6.3 Zona directa (db.digicore-09.test)

```
$TTL    86400
@       IN      SOA     ns1.digicore-09.test. admin.digicore-09.test. (
                        2026120501     ; Serial
                        3600           ; Refresh
                        900            ; Retry
                        604800         ; Expire
                        86400 )        ; Negative cache TTL

@           IN  NS      ns1.digicore-09.test.
@           IN  MX  10  correu.digicore-09.test.

ns1         IN  A       192.168.1.32
dev         IN  A       192.168.1.110
bd          IN  A       192.168.1.111
gestio      IN  A       192.168.1.112
correu      IN  A       192.168.1.113
client      IN  A       192.168.1.50

www         IN  CNAME   dev
git         IN  CNAME   dev
intranet    IN  CNAME   gestio
mail        IN  CNAME   correu
```

- **SOA**: és el registre principal de la zona. El més important és el **Serial**: l'he posat amb la data (any, mes, dia + 01). Cada vegada que canviï la zona l'he de pujar, perquè si no el servidor secundari no s'assabenta del canvi.
- **NS**: diu quin és el servidor de noms del domini.
- **MX**: diu quin servidor rep el correu. El 10 és la prioritat.
- **A**: relaciona un nom amb una IP.
- **CNAME**: són àlies, un altre nom per a la mateixa màquina.
- Els noms que acaben en punt (`ns1.digicore-09.test.`) són noms complets. Si t'oblides el punt, BIND hi afegeix el domini al darrere i queda malament.

### 6.4 Zona inversa (db.192.168.1)

```
@       IN      NS      ns1.digicore-09.test.

32      IN      PTR     ns1.digicore-09.test.
110     IN      PTR     dev.digicore-09.test.
111     IN      PTR     bd.digicore-09.test.
112     IN      PTR     gestio.digicore-09.test.
113     IN      PTR     correu.digicore-09.test.
50      IN      PTR     client.digicore-09.test.
```

Aquí només es posa l'últim número de la IP i el nom complet amb un registre **PTR**. Serveix per saber a quin nom correspon una IP.

---

## 7. Comprovar la configuració i arrencar el servei

Abans de reiniciar el servei he comprovat que no hi hagués errors amb les eines que demanava l'enunciat:

```bash
sudo named-checkconf
sudo named-checkzone digicore-09.test /etc/bind/zones/db.digicore-09.test
sudo named-checkzone 1.168.192.in-addr.arpa /etc/bind/zones/db.192.168.1
```

`named-checkconf` no treu res, i això vol dir que està bé. `named-checkzone` diu que ha carregat les dues zones amb el serial **2026120501** i surt **OK**:

![Validacions de la configuració](captures/02-validacions.png)

Després he reiniciat el servei i he mirat l'estat:

```bash
sudo systemctl restart named
sudo systemctl status named
```

Surt **active (running)**, o sigui que el servidor DNS està funcionant:

![Estat del servei named](captures/01-status-named.png)

---

## 8. Configurar el DNS al client Zorin

Al client he hagut de posar el meu servidor com a DNS. Ho he fet per terminal amb `nmcli`:

```bash
nmcli dev mod enp0s3 ipv4.dns 192.168.1.32 ipv4.dns-search digicore-09.test ipv4.ignore-auto-dns yes
nmcli dev mod enp0s8 ipv4.ignore-auto-dns yes
resolvectl status
```

- A la **enp0s3** (la de pont) li he posat el DNS 192.168.1.32 i el domini de cerca `digicore-09.test`.
- A la **enp0s8** (la NAT de VirtualBox) li he tret el DNS automàtic, perquè si no el client també preguntava al 10.0.2.3 (mira la incidència 2).

També es pot fer amb l'entorn gràfic: Configuració → Xarxa → engranatge de la connexió → IPv4 → DNS, treure "Automàtic" i posar `192.168.1.32`.

Amb `resolvectl status` es veu que la enp0s3 té com a DNS el **192.168.1.32** i el domini **digicore-09.test**, i que la enp0s8 ja no té cap DNS:

![DNS configurat al client](captures/03-dns-client.png)

**Com fer una consulta bàsica:**

```bash
dig dev.digicore-09.test                  # fa servir el DNS que té configurat el client
dig @192.168.1.32 dev.digicore-09.test    # pregunta directament al meu servidor
```

La diferència és que amb `@192.168.1.32` obligo `dig` a preguntar al meu servidor. Sense `@`, el client pregunta al seu resolutor local (`127.0.0.53`), i aquest després pregunta al meu servidor. Per això a les proves faig servir `@`, així estic segur de qui respon. Mirant la línia `;; SERVER:` es veu quin servidor ha contestat.

---

## 9. Proves amb dig des del client

### 9.1 Consulta d'un nom d'Internet (reenviadors i memòria cau)

```bash
dig @192.168.1.32 www.xtec.cat
dig @192.168.1.32 www.xtec.cat
```

El meu servidor no té la zona de `xtec.cat`, però la resol igualment perquè la pregunta als reenviadors. La resposta **no té el flag `aa`** perquè el meu servidor no és l'autoritat d'aquest domini. La segona vegada el *Query time* és gairebé **0 ms**, perquè la resposta ja estava guardada a la memòria cau.

![Consulta externa](captures/04-consulta-externa.png)

### 9.2 Registre A

```bash
dig @192.168.1.32 dev.digicore-09.test
```

Respon el meu servidor (`SERVER: 192.168.1.32#53`) i dona la IP **192.168.1.110**. Aquesta vegada sí que hi ha el flag **`aa`** (authoritative answer), perquè el meu servidor és el responsable d'aquest domini.

![Consulta A](captures/05-consulta-A.png)

### 9.3 Registre CNAME

```bash
dig @192.168.1.32 www.digicore-09.test
```

`www` és un àlies de `dev`. El servidor primer diu que `www` és un **CNAME** de `dev` i després dona la IP de `dev` (192.168.1.110).

![Consulta CNAME](captures/06-consulta-CNAME.png)

### 9.4 Registre PTR (consulta inversa)

```bash
dig @192.168.1.32 -x 192.168.1.111
```

Pregunto a quin nom correspon la IP 192.168.1.111 i em respon **bd.digicore-09.test**. Això surt de la zona inversa `1.168.192.in-addr.arpa`.

![Consulta PTR](captures/07-consulta-PTR.png)

### 9.5 Registre MX

```bash
dig @192.168.1.32 digicore-09.test MX
```

Surt que el correu del domini va a **correu.digicore-09.test** amb prioritat **10**.

![Consulta MX](captures/08-consulta-MX.png)

### 9.6 Consulta sense @ i transferència no autoritzada

```bash
dig dev.digicore-09.test
dig @192.168.1.32 digicore-09.test AXFR
```

A la primera, sense `@`, el `SERVER` que surt és el **127.0.0.53**, que és el resolutor local del Zorin. Ell passa la pregunta al meu servidor i per això la resposta és la mateixa.

A la segona intento copiar tota la zona des del client i surt **Transfer failed**, perquè la IP del client no està autoritzada a `allow-transfer`. Això està bé: no vull que qualsevol es pugui descarregar tots els noms del domini.

![Consulta sense @ i AXFR denegat](captures/11-client-sense-arroba-i-axfr-denegat.png)

---

## 10. Transferència de zona amb el company/a _(pendent, es fa a classe)_

Aquesta part la faré a classe amb _(nom del company/a)_. El que he de fer és:

1. Al meu `named.conf.local`, a la meva zona, afegir `allow-transfer { IP_COMPANY; };` i `also-notify { IP_COMPANY; };` perquè el seu servidor es pugui copiar la meva zona i rebi un avís quan canviï.
2. Afegir la seva zona com a **secundària**:
   ```
   zone "digicore-XX.test" {
       type slave;
       masters { IP_COMPANY; };
       file "/var/cache/bind/db.digicore-XX.test";
   };
   ```
   La zona secundària es guarda a **/var/cache/bind** i no a /etc/bind, perquè a Ubuntu el servei `named` funciona amb l'usuari `bind` i només pot escriure en aquesta carpeta (/etc/bind és només de lectura per a ell, i AppArmor tampoc el deixa).
3. Comprovar que la transferència va pel **port TCP 53**.
4. Fer un canvi a la zona, **pujar el serial** i comprovar que arriba al secundari.

_(Aquí aniran les captures 09-transferencia.png i 10-actualitzacio-secundari.png)_

---

## 11. Taula de comprovacions

| Ordre / consulta | Què esperava | Què ha sortit | Conclusió |
|---|---|---|---|
| `systemctl status named` | active (running) | active (running) | ✅ El servei funciona |
| `named-checkconf` | Cap error | No surt res | ✅ Sintaxi correcta |
| `named-checkzone digicore-09.test ...` | OK | loaded serial 2026120501, OK | ✅ Zona directa bé |
| `named-checkzone 1.168.192.in-addr.arpa ...` | OK | loaded serial 2026120501, OK | ✅ Zona inversa bé |
| `resolvectl status` (client) | DNS 192.168.1.32 | DNS 192.168.1.32 a la enp0s3 | ✅ El client fa servir el meu DNS |
| `dig @192.168.1.32 www.xtec.cat` | Resposta sense `aa` i la 2a més ràpida | _(omplir)_ | |
| `dig @192.168.1.32 dev.digicore-09.test` | 192.168.1.110 amb `aa` | _(omplir)_ | |
| `dig @192.168.1.32 www.digicore-09.test` | CNAME dev + 192.168.1.110 | _(omplir)_ | |
| `dig @192.168.1.32 -x 192.168.1.111` | bd.digicore-09.test | _(omplir)_ | |
| `dig @192.168.1.32 digicore-09.test MX` | 10 correu.digicore-09.test | _(omplir)_ | |
| `dig dev.digicore-09.test` (sense @) | SERVER 127.0.0.53 i 192.168.1.110 | _(omplir)_ | |
| `dig @192.168.1.32 digicore-09.test AXFR` (client) | Transfer failed | _(omplir)_ | |
| AXFR de la zona del company/a | Tota la seva zona | _(pendent classe)_ | |
| Canvi de serial al primari | El secundari té el serial nou | _(pendent classe)_ | |

---

## 12. Incidències

### Incidència 1: error en canviar el nom a /etc/hosts

- **Símptoma:** en executar `sudo sed -i 's/usuari/ns1/g' /etc/hosts/` surt `sed: can't read /etc/hosts/: Not a directory`.
- **Hipòtesi:** he escrit malament la ruta.
- **Prova:** he mirat l'ordre i al final hi havia una barra (`/etc/hosts/`). Amb la barra, Linux pensa que `hosts` és una carpeta, però és un fitxer.
- **Resultat:** l'error era la barra del final.
- **Correcció:** he tornat a executar l'ordre amb `/etc/hosts`, sense la barra (i ja amb el nom definitiu): `sudo sed -i 's/usuari/ns1-biel/g' /etc/hosts`.
- **Comprovació final:** amb `grep ns1-biel /etc/hosts` surt la línia `127.0.1.1 ns1-biel` (es veu a la captura 00c).

### Incidència 2: el client tenia dos servidors DNS

- **Símptoma:** després de posar el meu DNS a la enp0s3, a `resolvectl status` també sortia el DNS **10.0.2.3** a la enp0s8.
- **Hipòtesi:** el Zorin té un segon adaptador en NAT, i el DHCP de VirtualBox li dona el seu propi DNS. Llavors el client podria preguntar a aquest DNS i no al meu.
- **Prova:** he mirat `resolvectl status` i a la "Link 3 (enp0s8)" hi havia `DNS Servers: 10.0.2.3`.
- **Resultat:** la hipòtesi era correcta.
- **Correcció:** `nmcli dev mod enp0s8 ipv4.ignore-auto-dns yes` (la primera vegada vaig escriure `nmclli` i em va sortir "orden no encontrada", ho vaig tornar a escriure bé).
- **Comprovació final:** a `resolvectl status` la enp0s8 ja surt amb `Current Scopes: none` i només queda el 192.168.1.32 (captura 03).

---

## 13. Conclusions

**Què he après:**

- Com funciona un DNS per dins: la zona directa serveix per passar de nom a IP i la inversa per passar d'IP a nom.
- Per a què serveix cada registre: A, CNAME, MX, NS, PTR i SOA.
- Que el **serial** del SOA és molt important, perquè és el que mira el secundari per saber si ha de copiar la zona.
- Que és molt útil comprovar la configuració amb `named-checkconf` i `named-checkzone` abans de reiniciar, perquè si hi ha un error el servei no arrenca.
- La diferència entre fer `dig` amb `@servidor` i sense: amb `@` saps segur qui t'ha respost.
- El flag `aa` diu si la resposta és autoritativa (és meva) o si ve de fora.

**Què revisaria o milloraria:**

- El registre `client` apunta a la 192.168.1.50, però el meu Zorin té la 192.168.1.33. L'hauria de canviar a les dues zones i pujar el serial.
- Configurar el DNS del client amb `nmcli con mod` en lloc de `nmcli dev mod`, perquè la configuració es guardi encara que reiniciï el Zorin.
- Afegir seguretat a la transferència de zona amb una clau TSIG, i no només per IP.
- A classe hauré de canviar totes les IP per les de la xarxa de l'institut.

---

## 14. Fonts consultades

- Apunts i presentacions de DNS de la RA2 (Moodle)
- `man dig`, `man named-checkconf`, `man named-checkzone`
- Ubuntu Server Documentation - Domain Name Service (DNS)
- BIND9 Documentation - 3. Configurations and Zone Files
