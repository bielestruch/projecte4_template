# Tasca 09 - Servidor DNS amb BIND9

Alumne: Biel Estruch Jimenez 

Company:  Jean Colombo


## 1.1 Assignar el nom i comprovar les interfícies

#### Fes servir el nom complet assignat al servidor i comprova les interfícies i la ruta per defecte:

![alt text](/tasca09/captures/image-3%20.png)

#### Conserva l'entrada de localhost i adapta la línia local del servidor. Aquí XX és l'identificador de domini de la llegenda; per exemple, si és 17, escriu nsl.serveis17.test:

127.0.1.1 nsl.serveisXX.test nsl

#### Comprova el nom, les interfícies i la ruta per defecte:

![alt text](image-1.png)

## 1.2 Configurar una IP estàtica

#### Aquesta és la mateixa configuració inicial, abans de tenir BIND operatiu, expressada amb marcadors generals. Edita el fitxer Netplan existent dins de /etc/netplan/ i conserva'n la resta de la configuració necessària. Substitueix INTERFICIE_REAL pel nom trobat amb ip -br link, C pel tercer octet assignat, X pel darrer octet del servidor i G pel darrer octet de la passarel·la confirmada. 

#### Edita el mateix YAML i substitueix la llista de nameservers per 192.168.C.X; conserva la IP estàtica i la ruta:

![alt text](/tasca09/captures/image-2.png)

#### Valida i aplica la configuració:

![alt text](/tasca09/captures/image-4.png)

#### Confirma netplan try si la configuració és correcta. Fes aquestes comprovacions tant després de la configuració inicial com després del canvi posterior de DNS:

![alt text](/tasca09/captures/image-5.png)

![alt text](/tasca09/captures/image-6.png)

# Bloc 2. Instal·lar i protegir BIND9

## 2.1 Instal·lació

#### Instal·la el servei i les eines de diagnosi:

![alt text](/tasca09/captures/image-7.png)

No hem funciona