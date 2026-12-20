# Part en grup: comparativa de gestors web

**Grup 5 · 2n A SMX**
**Alumnes:** Jean David Colombo i Biel Estruch
**Data:** 20/12/2026
**Client:** Núvol Clar Serveis

---

## 1. Què hem fet

Cada un de nosaltres ha instal·lat i provat un gestor web a Ubuntu Server 26.04.1 LTS i n'ha fet una guia. Hem provat tres programes:

- **Cockpit**: port 9090.
- **Webmin**: port 10000.
- **Ajenti**: port 8000.

Ara posem en comú què ens ha passat amb cada un per poder dir quin és millor per a Núvol Clar Serveis.

---

## 2. Resum de cada gestor

### Cockpit

- S'instal·la directament amb `apt install cockpit` perquè ja està als repositoris d'Ubuntu.
- És el que hem instal·lat més ràpid.
- Problemes que vam tenir: la targeta host-only sense IP, el `dpkg` bloquejat per les actualitzacions automàtiques i l'avís del certificat.
- Per fer canvis has d'activar l'**accés administratiu** amb la contrasenya de `sudo`.
- Proves que vam fer: crear un grup, crear un usuari, ficar-lo al grup i canviar-li la contrasenya. Tot es fa amb pocs clics.

### Webmin

- No està als repositoris d'Ubuntu. Primer cal executar l'script oficial per afegir el seu repositori i després instal·lar-lo amb `apt`.
- Porta Perl i molts mòduls, i fa servir el seu propi servidor web (`miniserv.pl`).
- Problemes que vam tenir: el `dpkg` ocupat per `unattended-upgrades` i l'avís del certificat.
- Proves que vam fer: crear el grup `suport`, crear l'usuari `tecnic.webmin` i canviar-li la contrasenya des de **Change Passwords**.
- Té moltíssimes opcions, però al principi costa trobar les coses.

### Ajenti

- Tampoc està als repositoris. Es fa servir l'script `install-venv.sh`, que instal·la Python, compiladors i moltes llibreries.
- A Ubuntu 26.04 l'script fallava perquè demana el paquet `ntpdate`, que ja no existeix. Vam haver de canviar-lo per `ntpsec-ntpdate` amb `sed`.
- També es tancava la sessió sola quan les actualitzacions reiniciaven el servei.
- **No té cap apartat per crear usuaris ni grups.** Ho vam haver de fer igualment amb comandes (`groupadd`, `useradd`, `chpasswd`) des de la seva terminal web.
- La pantalla és neta i maca, però té poques eines.

---

## 3. Taula comparativa

| | Cockpit | Webmin | Ajenti |
| --- | --- | --- | --- |
| **Dificultat d'instal·lació** | Fàcil | Mitjana | Difícil |
| **Com s'instal·la** | `apt` (repositoris d'Ubuntu) | Script oficial + `apt` | Script oficial (s'ha d'arreglar) |
| **Dependències** | Poques (mòduls de Cockpit) | Perl i mòduls de Perl, OpenSSL | Python, compiladors i moltes llibreries |
| **Port d'accés** | 9090 | 10000 | 8000 |
| **Facilitat d'ús** | Molt fàcil | Complicat al principi | Fàcil però amb poques opcions |
| **Usuaris i grups** | Sí, amb clics | Sí, amb clics | No, cal la terminal |
| **Canviar contrasenyes** | Sí | Sí | Només per terminal |
| **Serveis** | Sí | Sí | Sí (cal elevar permisos) |
| **Xarxa i discos** | Sí | Sí | No |
| **Altres coses** | Terminal, logs, mètriques, actualitzacions | Apache, Samba, DNS, MySQL, tallafoc, molts mòduls | Gestor de fitxers, editor, terminal, paquets |
| **Problemes trobats** | Pocs | Pocs | Bastants |

A tots tres et surt l'avís de "La connexió no és privada" perquè fan servir un certificat autosignat.

---

## 4. Recomanació per a Núvol Clar Serveis

**Recomanem Cockpit.**

Per què:

1. **És el més fàcil d'instal·lar.** Està als repositoris d'Ubuntu i rep les actualitzacions amb la resta del sistema.
2. **És el més fàcil de fer servir.** Les tasques de cada dia (usuaris, serveis, logs, actualitzacions) es fan amb pocs clics i el tècnic no s'hi perd.
3. **És segur.** Fa servir els mateixos usuaris de Linux i, per canviar res, cal posar la contrasenya de `sudo`.
4. **Gasta pocs recursos.** Només s'engega quan algú s'hi connecta.

**Webmin** el posaríem en segon lloc. Si algun dia l'empresa necessita configurar serveis com Samba, DNS o Apache des del navegador, Webmin té més opcions que Cockpit. Però és més difícil d'aprendre.

**Ajenti no el recomanem.** Ha estat el més difícil d'instal·lar, ens ha donat més problemes i no deixa gestionar usuaris, grups, xarxa ni discos. Al final acabes fent servir la terminal igual que per SSH.

### Consells de seguretat per a qualsevol dels tres

- Posar un certificat de veritat (per exemple de Let's Encrypt) en comptes de l'autosignat.
- No obrir el port del gestor a Internet. Millor fer-lo servir només des de la xarxa interna o per VPN.
- Mantenir el gestor i el sistema actualitzats.

---

## 5. Ús d'IA

Hem fet aquesta part amb ajuda de Claude (IA). Li hem passat les nostres guies i ens ha ajudat a ordenar la comparativa i a redactar el text.
