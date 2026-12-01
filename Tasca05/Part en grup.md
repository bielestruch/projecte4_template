## 4. Elecció dels mitjans i ubicació (Regla 3-2-1)

### Mitjà 1 (local): NAS

- **Mitjà concret:** NAS d'empresa amb RAID 5 o 6 i 4 a 8 TB útils.
- **Ubicació:** a l'oficina, en una sala diferent de la del servidor, per reduir el risc d'un incident que afecti tots dos.
- **Ús:** és la còpia que s'utilitza en la majoria de restauracions, perquè la xarxa local és molt ràpida.
- **Seguretat:** accés amb usuaris separats i doble factor.
- **Avís:** el RAID protegeix davant la fallada d'un disc, però no substitueix la còpia. Si s'esborra un fitxer o entra un ransomware, el RAID copia l'error.

### Mitjà 2 (extern): núvol

- **Mitjà concret:** emmagatzematge al núvol amb còpies **xifrades** abans de pujar-les.
- **Proveïdor proposat:** **Microsoft Azure (Blob Storage)**, en una regió de la UE, per complir el RGPD. Una alternativa és Google Cloud Storage.
- **Mida estimada:** pla d'1 a 2 TB.
- **Connexió:** la fibra simètrica de 600 Mbps permet pujar les còpies nocturnes sense problema.

### Ubicació fora de lloc

| Còpia externa | Ubicació | Responsable |
|---|---|---|
| **Còpia lògica** al núvol | Centre de dades d'Azure (UE), amb xifratge propi de l'empresa | **Responsable de sistemes**: gestiona la configuració, la monitorització i les alertes. |
| **Còpia física** al disc dur extern (mensual) | Fora de l'oficina: a casa del gerent o en una caixa de seguretat | **Gerent o persona designada**: custodia el disc i el porta a l'oficina només per fer la còpia mensual. |

La clau de xifratge es guarda per separat i la coneixen almenys dues persones (responsable de sistemes i gerent), perquè, si falten, es pugui restaurar igualment.

### Resum de la regla 3-2-1

| Regla | Aplicació |
|---|---|
| **3 còpies** | Original al servidor, còpia al NAS i còpia al núvol |
| **2 mitjans diferents** | NAS (discos) i núvol |
| **1 còpia fora de lloc** | Núvol xifrat i disc dur extern fora de l'oficina |

---

## 5. Estratègia de recuperació (Comptabilitat/Clients)

### Compliment de l'RPO (4 hores)

- Les bases de dades es copien **cada 4 hores** en horari laboral (8:00, 12:00, 16:00 i 20:00), de manera que, si hi ha una fallada, es perden com a màxim 4 h de feina.
- Les còpies es fan amb bolcat consistent o instantània LVM, perquè no quedin corruptes.
- Si l'empresa vol reduir encara més la pèrdua, es poden activar els registres de transaccions de la base de dades.
- Es monitoritza cada còpia i es reben alertes si falla. Una còpia que falla en silenci faria perdre l'RPO.

### Compliment de l'RTO (4 hores)

La còpia més recent és al **NAS local**, de manera que la restauració no depèn d'Internet. La cadena de restauració és curta: **completa setmanal + última diferencial + incrementals del dia**.

| Pas | Acció | Temps estimat |
|---|---|---|
| 1 | Detectar l'incident i decidir restaurar | 15 min |
| 2 | Preparar el servidor (el mateix, o un de nou a partir de la imatge i la configuració guardades) | 30 a 60 min |
| 3 | Copiar les còpies necessàries des del NAS (20 GB per xarxa local, uns pocs minuts) | 10 min |
| 4 | Restaurar la completa, la diferencial i els incrementals | 30 a 45 min |
| 5 | Comprovar la integritat i que l'aplicació funciona | 30 min |
| 6 | Tornar a donar accés als usuaris | 15 min |
| | **Total estimat** | **aprox. 2 a 3 h** |

El total és inferior a **4 hores**, amb un marge de seguretat.

### Si el NAS també falla o l'incident afecta tota l'oficina

- Es restaura des del **núvol**. Els 20 GB de bases de dades es descarreguen amb la fibra de 600 Mbps en pocs minuts en condicions ideals.
- Si el núvol també estigués compromès (per exemple, per ransomware), es fa servir el **disc extern desconnectat**, que conserva la darrera còpia completa mensual.


### Prova i manteniment

- **Prova de restauració mensual** en un entorn de prova, per comprovar que les còpies serveixen i que l'RTO es compleix.
- **Documentar** el procediment pas a pas dins del DRP, perquè el pugui executar qualsevol membre de l'equip.
- **Revisar** el pla cada any o quan canviï la infraestructura (mida de les dades, nous servidors, etc.).