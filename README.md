# Infrastructure Monitoring Dashboard 

## Descripción

Proyecto de monitorización de infraestructura Linux desarrollado mediante Prometheus, Node Exporter y Grafana.

Permite recopilar, consultar y visualizar métricas del sistema operativo y del tráfico de red mediante un dashboard centralizado.

## Objetivos

- Monitorizar el rendimiento de un sistema Linux.
- Visualizar el uso de CPU, memoria RAM y almacenamiento.
- Supervisar el tráfico de red entrante y saliente.
- Configurar alertas ante niveles elevados de utilización de recursos.

## Tecnologías utilizadas

- Ubuntu Linux
- Prometheus
- Node Exporter
- Grafana
- PromQL

## Arquitectura

Ubuntu Linux → Node Exporter → Prometheus → Grafana

## Características

- Monitorización de CPU.
- Monitorización de memoria RAM.
- Monitorización de disco.
- Tráfico de red recibido y transmitido.
- Dashboard de visualización en Grafana.
- Alertas configuradas para CPU, RAM y disco.

## Dashboard

### Vista general

![Dashboard completo](screenshots/Dashboard%20completo%20de%20grafana.png)

### Vista de monitorización

![Dashboard de Grafana](screenshots/Dashboard%20grafana1.png)

## Umbrales de alertas

| Indicador | Umbral |
|---|---:|
| CPU | 80 % |
| RAM | 85 % |
| Disco | 90 % |

## Estructura del proyecto

```text
infrastructure-monitoring-dashboard/
├── prometheus/
│   └── prometheus.yml
├── queries/
│   └── monitoring_queries.md
├── screenshots/
│   ├── Dashboard completo de grafana.png
│   └── Dashboard grafana1.png
├── README.md
└── .gitignore
```

## Consultas PromQL

Las consultas utilizadas para monitorizar los recursos se encuentran en:

`queries/monitoring_queries.md`

## Configuración de Prometheus

La configuración utilizada se encuentra en:

`prometheus/prometheus.yml`

## Estado del proyecto

- Monitorización y visualización: implementadas.
- Alertas de CPU, RAM y disco: configuradas y verificadas.
- Notificaciones por correo electrónico: pendientes de configuración SMTP.

## Autor

Christian Guerrero Ledesma

Proyecto académico y práctico de monitorización de infraestructura y redes.
