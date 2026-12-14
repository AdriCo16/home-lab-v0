# Configuración de red

## 1. Entorno de red

El Home Lab se encuentra conectado a una red doméstica proporcionada por Liberty Costa Rica.

La conexión actual del equipo se realiza mediante Wi-Fi a través del router doméstico.

## 2. Interfaces de red

| Interfaz | Estado | Descripción |
|---|---|---|
| lo | UNKNOWN | Interfaz de loopback |
| enx00e06a0080d8 | DOWN | Interfaz Ethernet |
| wlp2s0 | UP | Interfaz Wi-Fi activa |

## 3. Configuración IPv4

| Parámetro | Valor |
|---|---|
| Dirección IP del equipo | 192.168.40.19 |
| Máscara de subred | 255.255.255.0 (/24) |
| Dirección de red | 192.168.40.0 |
| Gateway predeterminado | 192.168.40.1 |
| Dirección broadcast | 192.168.40.255 |
| Método de asignación | DHCP |

La dirección IP del equipo es privada y pertenece al rango de direcciones de la red local.

La dirección fue asignada mediante DHCP, por lo que podría cambiar con el tiempo.

## 4. Configuración DNS

| Parámetro | Valor |
|---|---|
| Servidor DNS | 192.168.40.1 |
| Dominio de búsqueda | home.lla.com |

El router doméstico proporciona el servidor DNS utilizado actualmente por el equipo.

DNS permite resolver nombres de dominio, como `google.com`, a direcciones IP.

## 5. Conceptos de red estudiados

### DHCP

El protocolo DHCP (Dynamic Host Configuration Protocol) permite asignar automáticamente parámetros de configuración de red a los dispositivos.

Entre estos parámetros se encuentran:

- Dirección IP.
- Máscara de subred.
- Puerta de enlace.
- Servidores DNS.

El proceso de asignación se conoce como DORA:

1. Discover.
2. Offer.
3. Request.
4. Acknowledge.

Una dirección asignada mediante DHCP puede cambiar con el tiempo. Una reserva DHCP permite asociar un dispositivo con una dirección determinada.

### DNS

El sistema DNS (Domain Name System) permite traducir nombres de dominio a direcciones IP.

Actualmente, el equipo utiliza el router doméstico como servidor DNS.

### Puertos y protocolos

Los puertos permiten identificar servicios y aplicaciones dentro de un dispositivo.

Algunos puertos habituales:

| Puerto | Servicio |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |

Los protocolos de transporte estudiados son:

- **TCP:** proporciona mecanismos de conexión, entrega ordenada y retransmisión de datos.
- **UDP:** permite enviar datagramas sin establecer una conexión previa y sin garantizar su entrega.

## 6. Pruebas de conectividad

Se realizaron pruebas mediante ICMP utilizando el comando `ping`.

| Destino | Propósito | Resultado |
|---|---|---|
| 192.168.40.1 | Comprobar conectividad con el gateway | Exitoso |
| 1.1.1.1 | Comprobar conectividad IP hacia Internet | Exitoso |
| google.com | Comprobar resolución DNS y conectividad | Exitoso |

### Resultados

- Las tres pruebas recibieron respuesta.
- No se registró pérdida de paquetes.
- Se confirmó la comunicación con el router.
- Se confirmó conectividad con una dirección IP externa.
- Se confirmó la resolución DNS de un dominio público.

**Conclusión:** La configuración de red actual permite la comunicación local, el acceso a Internet y la resolución de nombres de dominio.

## 7. Consideraciones para el Home Lab

- La dirección IP actual se obtiene mediante DHCP.
- Los servicios alojados en el equipo podrían requerir una dirección IP estable para facilitar el acceso desde otros dispositivos.
- Se estudiará la posibilidad de utilizar una reserva DHCP.
- Se evaluará el uso de un servidor DNS propio mediante Pi-hole.
- No se han realizado modificaciones en la configuración del router.

## 8. Próximos pasos

- [x] Identificar las interfaces de red.
- [x] Identificar la dirección IP y el gateway.
- [x] Identificar el servidor DNS.
- [x] Comprobar conectividad local y externa.
- [x] Estudiar DHCP.
- [x] Estudiar DNS.
- [x] Introducir puertos y protocolos.
- [ ] Instalar y configurar Docker.
- [ ] Implementar los primeros servicios del Home Lab.# Configuración de red

