# databases

Metriche dei database, raccolte dagli exporter che girano accanto a ciascun database.

| Dashboard | Cosa mostra |
|---|---|
| **MongoDB Database** | Operazioni, connessioni, replica e uso delle risorse, da Percona mongodb_exporter. |
| **PostgreSQL Database** | Connessioni, transazioni, lock, cache e dimensioni, da postgres-exporter. Scegli l'istanza con la variabile *Exporter endpoint*. |

Le dashboard sono gestite come codice in [smeup/KS_200-grafana-res](https://github.com/smeup/KS_200-grafana-res) (`dashboards/databases/`): vanno modificate lì, non dalla UI.
