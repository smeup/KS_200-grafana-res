# ahd

Base del cluster: infrastruttura Kubernetes, GitOps, identità e metriche degli host.

| Dashboard | Cosa mostra |
|---|---|
| **Infrastructure Monitoring** | Stato e utilizzo di nodi, workload e volumi persistenti Kubernetes. Parti da qui. |
| **Argo CD Monitoring** | Sync e health delle applicazioni Argo CD, attività di sync e readiness dei workload. |
| **Keycloak** | Metriche native (Micrometer) di Keycloak: sessioni, login, JVM, HTTP. |
| **Node Exporter Full** | Metriche Linux per host da node_exporter: CPU, memoria, disco, rete. |

Le dashboard sono gestite come codice in [smeup/KS_200-grafana-res](https://github.com/smeup/KS_200-grafana-res) (`dashboards/ahd/`): vanno modificate lì, non dalla UI.
