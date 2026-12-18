

# Prometheus Monitoring Queries

## 1. Uso de CPU (%)

```promql
100 * (1 - avg by(instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

## 2. Uso de memoria RAM (%)

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
)
```

## 3. Uso de disco (%)

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{
    mountpoint="/",
    fstype!="tmpfs"
  }
  /
  node_filesystem_size_bytes{
    mountpoint="/",
    fstype!="tmpfs"
  }
)
```

## 4. Tráfico de red recibido (bits/s)

```promql
rate(node_network_receive_bytes_total{device="ens37"}[5m]) * 8
```

## 5. Tráfico de red transmitido (bits/s)

```promql
rate(node_network_transmit_bytes_total{device="ens37"}[5m]) * 8
```

---

## Alertas configuradas

| Indicador | Umbral |
|---|---:|
| CPU | 80 % |
| RAM | 85 % |
| Disco | 90 % |
