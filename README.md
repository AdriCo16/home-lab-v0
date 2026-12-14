# Home Lab v0

Proyecto personal de laboratorio doméstico desarrollado durante el período de vacaciones 2026–2027.

## Acerca del proyecto

Este proyecto consiste en construir y documentar un entorno de Home Lab utilizando una computadora portátil Lenovo IdeaPad Slim 3 con Ubuntu.

El objetivo principal es adquirir experiencia práctica en administración de sistemas Linux, redes, virtualización y contenedores, desarrollando conocimientos relacionados con la infraestructura de TI.

La computadora se utilizará temporalmente como entorno de laboratorio, sin dejar de ser mi equipo personal y académico principal.

## Hardware

| Componente | Especificación |
|---|---|
| Equipo | Lenovo IdeaPad Slim 3 15ARP10 |
| Procesador | AMD Ryzen 7 170 with Radeon Graphics |
| Núcleos / Hilos | 8 / 16 |
| Memoria RAM | 12 GB |
| Almacenamiento | SSD NVMe de 476.9 GB |
| Virtualización | AMD-V |

## Software

| Componente | Estado |
|---|---|
| Ubuntu 26.04.1 LTS | Instalado |
| KDE Plasma | Instalado |
| Git | Configurado |
| SSH / GitHub | Configurado |
| Docker Engine | Pendiente de instalación |

## Objetivos de aprendizaje

- Administración de sistemas Linux.
- Autenticación SSH y acceso remoto.
- Control de versiones con Git y GitHub.
- Redes y servicios de red.
- Docker y Docker Compose.
- Implementación y administración de servicios.
- Monitoreo y resolución de problemas.
- Sincronización y respaldos de datos.

## Servicios planificados

| Servicio | Propósito | Estado |
|---|---|---|
| Syncthing | Sincronización de archivos | Planificado |
| Uptime Kuma | Monitoreo de servicios | Planificado |
| Portainer | Administración de contenedores | Planificado |
| Pi-hole | Filtrado DNS y aprendizaje de redes | Planificado |

Se podrán incorporar otros servicios conforme avance el proyecto.

## Estructura del repositorio

```text
home-lab-v0/
├── docs/
├── docker/
│   ├── syncthing/
│   ├── uptime-kuma/
│   ├── portainer/
│   └── pihole/
├── scripts/
├── README.md
└── .gitignore
```

## Metodología del proyecto

Este es un proyecto de aprendizaje práctico. Cada implementación debe documentarse, incluyendo las decisiones de configuración, los comandos utilizados, los problemas encontrados y las lecciones aprendidas.

El objetivo no es simplemente implementar servicios, sino comprender cómo funciona la infraestructura que los sostiene.

## Estado del proyecto

**Fase 1 — Configuración inicial y documentación**

- [x] Inventario de hardware.
- [x] Documentación del sistema operativo.
- [x] Configuración de Git.
- [x] Autenticación SSH con GitHub.
- [x] Creación del repositorio.
- [ ] Documentación de redes.
- [ ] Instalación y configuración de Docker.
- [ ] Implementación del primer servicio.

---

Proyecto personal | Costa Rica | 2026–2027
