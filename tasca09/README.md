# Tasca 09 - Servidor DNS amb BIND9

Alumne: Biel Estruch Jimenez 

Company:  Jean Colombo


## 1.1 Assignar el nom i comprovar les interfícies

#### Fes servir el nom complet assignat al servidor i comprova les interfícies i la ruta per defecte:

![alt text](/tasca09/captures/image-3%20.png)

#### Conserva l'entrada de localhost i adapta la línia local del servidor. Aquí XX és l'identificador de domini de la llegenda; per exemple, si és 17, escriu nsl.serveis17.test:

127.0.1.1 nsl.serveisXX.test nsl

#### Comprova el nom, les interfícies i la ruta per defecte:

![alt text](/tasca09/captures/image-1.png)

## 1.2 Configurar una IP estàtica

#### Aquesta és la mateixa configuració inicial, abans de tenir BIND operatiu, expressada amb marcadors generals. Edita el fitxer Netplan existent dins de /etc/netplan/ i conserva'n la resta de la configuració necessària. Substitueix INTERFICIE_REAL pel nom trobat amb ip -br link, C pel tercer octet assignat, X pel darrer octet del servidor i G pel darrer octet de la passarel·la confirmada. 

#### Edita el mateix YAML i substitueix la llista de nameservers per 192.168.C.X; conserva la IP estàtica i la ruta:

![alt text](/tasca09/captures/image-2.png)

#### Valida i aplica la configuració:

![alt text](/tasca09/captures/image-4.png)

#### Confirma netplan try si la configuració és correcta. Fes aquestes comprovacions tant després de la configuració inicial com després del canvi posterior de DNS:

![alt text](/tasca09/captures/image-5.png)

![alt text](/tasca09/captures/image-6.png)

![alt text](/tasca09/captures/image-7.png)

![alt text](/tasca09/captures/image-9.png)

No hem funciona per el ruter

# Bloc 2. Instal·lar i protegir BIND9

## 2.1 Instal·lació

#### Instal·la el servei i les eines de diagnosi:

![alt text](/tasca09/captures/image-9.png)

![alt text](/tasca09/captures/image-11.png)

## 2.2 Limitar les consultes i establir el reenviador absolut

#### Edita /etc/bind/named.conf.options. En aquest exemple, C és el tercer octet de la xarxa i X és el darrer octet de la IP del servidor. Substitueix-los abans de desar el fitxer:

![alt text](/tasca09/captures/image-12.png)

#### Comprova la sintaxi, reinicia el servei i consulta un domini extern:

![alt text](/tasca09/captures/image-13.png)

![alt text](/tasca09/captures/image-14.png)

# Bloc 3. Crear les zones directa i inversa

## 3.1 Declarar les zones
 
#### Crea el directori dels fitxers de zona:

![alt text](/tasca09/captures/image-15.png)

#### Edita /etc/bind/named.conf.local i declara la zona pròpia i la zona inversa del segment /24. Substitueix XX pel codi de la zona, C pel tercer octet de la xarxa i IP_SECUNDARI_AUTORITZAT per la IP real del secundari del company:

![alt text](/tasca09/captures/image-16.png)

#### Alternativa: fitxers directament a /etc/bind/

![alt text](/tasca09/captures/image-18.png)

![alt text](/tasca09/captures/image-17.png)

## 3.2 Crear el fitxer de zona directa
 
 ![alt text](/tasca09/captures/image-19.png)