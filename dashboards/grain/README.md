# grain

Servizi della piattaforma smeup.

| Dashboard | Cosa mostra |
|---|---|
| **Services Monitoring** | Traffico, latenza ed errori dei servizi. Parti da qui. |
| **Rest API** | Traffico delle action di RestAPI (me-java-restapi), latenza, errori, utilizzo e risorse dei pod. |
| **AS400Proxy** | Applicazione AS400Proxy, JVM, timeout, attività di utenti e applicazioni. |

Le dashboard sono gestite come codice in [smeup/KS_200-grafana-res](https://github.com/smeup/KS_200-grafana-res) (`dashboards/grain/`): vanno modificate lì, non dalla UI.
