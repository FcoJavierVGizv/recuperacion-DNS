# Configuración de DNS con BIND

Servidor DNS primario y secundario con BIND en la red 192.168.57.0/24,
automatizado con Vagrant. Dominio utilizado: **javier.test**

## 1. Esquema de la red

| Nombre  | IP             | Función                       |
|---------|----------------|-------------------------------|
| ns1     | 192.168.57.10  | DNS primario                  |
| ns2     | 192.168.57.11  | DNS secundario                |
| server1 | 192.168.57.100 | Registro A (alias www)        |
| server2 | 192.168.57.101 | Registro A                    |
| mail    | 192.168.57.102 | Registro A y MX (prioridad 10)|

## 2. Requisitos previos

- VirtualBox
- Vagrant

![Versión de Vagrant](img/01-vagrant-version.png)

## 3. Máquinas virtuales

El `Vagrantfile` crea tres máquinas Debian: **ns1** (primario), **ns2**
(secundario) y **cliente** (192.168.57.20, para las pruebas). En ns1 y ns2
se instala BIND automáticamente.

    vagrant up
    vagrant status

![Estado de las máquinas](img/02-vagrant-status.png)

![Servicio named activo en ns1](img/03-named-activo.png)

### Instalación y configuración

El aprovisionamiento del `Vagrantfile` instala BIND en ns1 y ns2:

    apt-get update
    apt-get install -y bind9 bind9utils dnsutils

Después copia los archivos de `config` a `/etc/bind/`, comprueba la sintaxis
con `named-checkconf` y reinicia el servicio `named`.

| Archivo              | Servidor  | Para qué sirve                      |
|----------------------|-----------|-------------------------------------|
| named.conf.options   | ns1 y ns2 | Reenvío, caché y recursividad       |
| named.conf.local.ns1 | ns1       | Zonas como primario y permiso a ns2 |
| named.conf.local.ns2 | ns2       | Zonas como secundario               |
| db.javier.test       | ns1       | Registros de la zona directa        |
| db.192.168.57        | ns1       | Registros de la zona inversa        |

## 4. Reenvío y caché

En `config/named.conf.options` ambos servidores reenvían las consultas
externas a 1.1.1.1 y solo permiten recursividad a la red 192.168.57.0/24.

La segunda consulta tarda menos porque la respuesta está en la caché:

![Caché en ns1](img/04-cache.png)

![Reenvío desde ns2](img/05-reenvio-ns2.png)

## 5. Zonas en el servidor primario

En ns1 se definen la zona directa `javier.test` (registros NS, A, CNAME y MX)
y la inversa `57.168.192.in-addr.arpa` (registros PTR). La transferencia
de zona solo se permite a ns2 (192.168.57.11).

![Comprobación de las zonas](img/06-zonas-ok.png)

## 6. Servidor secundario

ns2 obtiene las dos zonas de ns1 mediante transferencia de zona. En los
registros del sistema se ve que la transferencia termina correctamente:

![Transferencia de zona en los registros](img/07-log-transferencia.png)

## 7. Pruebas de transferencia de zona (AXFR)

Desde el secundario (ns2) la transferencia funciona, porque su IP está
permitida en `allow-transfer`:

![AXFR desde ns2](img/08-axfr-ns2.png)

Desde otro equipo de la misma red (cliente, 192.168.57.20) se rechaza:

![AXFR rechazado desde el cliente](img/09-axfr-cliente.png)

## 8. Pruebas de los registros

Zona directa (registros A, CNAME, NS y MX):

    dig @192.168.57.10 server1.javier.test
    dig @192.168.57.10 www.javier.test
    dig @192.168.57.10 javier.test NS
    dig @192.168.57.10 javier.test MX

![Pruebas de la zona directa](img/10-pruebas-directa.png)

Zona inversa (registros PTR):

    dig @192.168.57.10 -x 192.168.57.100

![Pruebas de la zona inversa](img/11-pruebas-inversa.png)

## 9. Puesta en marcha

Basta con descomprimir el archivo y ejecutar `vagrant up`. Las tres máquinas
se crean y BIND queda configurado automáticamente.

![Comprobación tras arrancar desde cero](img/12-desde-cero.png)