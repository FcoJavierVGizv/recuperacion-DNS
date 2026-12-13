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