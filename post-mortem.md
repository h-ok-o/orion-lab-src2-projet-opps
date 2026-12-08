# Rapport de Post-Mortem Blameless — Incident Orion

*Ce document suit la méthodologie d'analyse post-incident sans recherche de coupable (blameless). Il analyse les défaillances systémiques, les signaux de télémétrie et les processus de décision opérationnelle.*

---

## 1. Informations générales et Rôles

| Information | Valeur |
|---|---|
| **Groupe / Trinôme** | AIOPPS |
| **Date et heure de l'incident** | 2026-12-03 17:00 UTC (début des erreurs estimé à 17:00:16) |
| **Durée totale de l'incident** | environ 10 min 15 s de dégradation (17:00:16 à 17:10:31) ; 19 min 41 s jusqu'à la clôture à 17:19:57 |
| **Incident Commander (IC)** | julien zeybel |
| **Mitigator** | boran yildiz |
| **Investigator(s)** | miguel ferreira |

---

## 2. Résumé exécutif

Le 3 décembre 2026, Orion a renvoyé des erreurs 5xx pendant environ 10 minutes. Le redémarrage du service gateway à 17:10:31 a rétabli le service. La détection a été rapide (alerte à +74 s, déclaration à +2 min), la mitigation tardive (8 min 14 s entre la déclaration et le premier levier). La cause racine déclarée est un lien défaillant entre la gateway et les backends.

- **Symptôme utilisateur** : erreurs HTTP 5xx (codes 500, 502, 503 et 504) sur les requêtes des trois équipes (`dev`, `rh`, `support`), observées sur le backend simulé, sur la gateway puis sur le backend ollama.
- **SLO impacté** : disponibilité (alerte page de burn rate) et fraîcheur de l'indexation (alerte ticket). Les SLO de latence et de qualité ne sont pas franchis (capture n°5).
- **Impact métier** : environ 0,55 à 0,6 req/s de 5xx pendant environ 10 minutes (captures n°1 et n°7), pour un trafic hors 429 de l'ordre de 0,6 à 0,7 req/s (capture n°5). Le taux d'erreurs réel est donc estimé entre 85 % et 100 %, soit 9 à 10 minutes d'indisponibilité équivalente. Il n'a pas été mesuré directement : la règle `job:traefik_errors:ratio_rate*` était fausse pendant le Game Day (voir sections 4 et 7).

> **Rédacteur / Signature de la section** : julien zeybel - IC

---

## 3. Chronologie des événements (Timeline)

Heures en UTC. Les heures viennent de `timeline.md` ; le début des erreurs est déduit du MTTD enregistré (déclaration de 17:02:17 moins 120,9 s) et leur fin du redémarrage de la gateway et des captures.

| Heure (UTC) | Acteur / Rôle | Événement / Action | Justification ou Preuve |
|---|---|---|---|
| `16:56:16` | Console | Ouverture de la session game day | `timeline.md` |
| `17:00:16` | Système | Début des erreurs 5xx | MTTD de 120,9 s ; premières erreurs visibles vers 17:00:30 (captures n°1 et n°4) |
| `17:01:30` | Alertmanager | Alerte `OrionSLODisponibiliteBurnRatePage` | `timeline.md`, capture n°2 ; valeur de l'expression à 0,075, premier point au-dessus de 0,072 (capture n°7) |
| `17:02:17` | IC | Déclaration formelle de l'incident (critical) | MTTD de 120,9 s |
| `17:03:57` | Alertmanager | Alerte `OrionWorkerFraicheurIndexationTicket` | `timeline.md`, capture n°2 |
| `17:05` | Système | Le SLI de disponibilité sur 8 min passe sous 80 % | Capture n°5 |
| `17:09:08` | Investigator | Observation : erreurs 500 sur le backend simulé | `sum by (team, backend, code) (rate(gateway_requests_total{code=~"5.."}[1m]))` |
| `17:10:28` | Investigator | Observation : erreurs 500 sur la gateway | `{service=~"gateway", level="ERROR"}` |
| `17:10:31` | Mitigator | Redémarrage du service gateway | Justifié par l'observation de 17:10:28 |
| `17:10:30` à `17:11` | Système | Les 5xx retombent à 0 | Captures n°1 et n°5 |
| `17:11:30` | Système | Dernier point visible : dernier cycle réussi du worker vieux d'environ 705 s | Capture n°6 |
| `17:16:57` | Investigator | Observation : erreurs 500 sur le backend ollama | Même requête PromQL qu'à 17:09:08 |
| `17:18:26` | IC | Déclaration de cause racine : lien gateway – backends défaillant | Requête PromQL des 5xx |
| `17:18:31` | IC | Deux doublons de la déclaration précédente (requête avec le suffixe `dd`) | `timeline.md` |
| `17:19` | Système | Le SLI de disponibilité sur 8 min revient à 100 % | Capture n°5 |
| `17:19:25` | IC | Même déclaration, avec la requête LogQL ajoutée | `{service=~"gateway", level="ERROR"}` |
| `17:19:57` | IC | Clôture de l'incident : retour à la normale après le redémarrage de la gateway | `timeline.md` |

Délais clés : alerte 74 s après le début, déclaration 47 s après l'alerte, premier constat 6 min 51 s après la déclaration, mitigation 8 min 14 s après la déclaration et 10 min 15 s après le début.

> **Rédacteur / Signature de la section** : julien zeybel - IC

---

## 4. Signaux d'observabilité et démarche d'investigation

- **Méthode appliquée** : RED sur les services (débit, erreurs, durée par `team`, `backend` et `code` sur la gateway), puis USE de façon limitée (file d'attente et cache d'embeddings de la gateway, âge du dernier cycle du worker). L'équipe est partie de l'alerte de burn rate, puis a isolé la gateway par les logs d'erreur. Aucune corrélation par `trace_id` ni consultation de Tempo n'apparaît dans la chronologie.
- **Signaux explorés** :
  1. *Métriques (Prometheus)* : le panneau Grafana « Erreurs HTTP 5xx par équipe et backend » (capture n°1) montre une hausse vers 17:00:30, un plateau de 0,15 à 0,22 req/s par série jusqu'à 17:10, puis un retour à 0 vers 17:11 ; les douze séries sont `backend=ollama`, codes 500 à 504. Le tableau RED (capture n°3) montre un débit de tokens proche de 0 de 17:00 à 17:10 avec un rattrapage à environ 220 tokens/s ensuite, et un trou des courbes de latence et de TTFT de 17:04 à 17:11, alors que les requêtes entrantes ne baissent pas. La fraîcheur du worker (capture n°6) passe de 440 s à 17:07 à environ 705 s à 17:11:30.
  2. *Journaux (Loki)* : la requête `{service=~"gateway", level="ERROR"}` renvoie 182 lignes `ERROR` sur 15 minutes, en continu dès 17:00 et aucune avant (capture n°4). Les messages sont masqués (`msg=[REDACTED]`) par la configuration Alloy du groupe (section 8).
  3. *Traces distribuées (Tempo)* : non exploitées pendant l'exercice ; l'export ne contient que 50 traces de 16:20 à 16:38, avant l'incident.

**Biais de mesure à connaître** : le SLI de disponibilité, le burn rate et la requête de l'alerte (captures n°5 et n°7) lisent `job:traefik_errors:ratio_rate8m` et `ratio_rate40s`. Ces règles s'écrivaient `A or vector(0) / B` : en PromQL, `/` est prioritaire sur `or`, elles renvoyaient donc le débit de 5xx en req/s (environ 0,56 à 17:10) et non un ratio. Les panneaux affichaient « 56 % » pour un débit. Le taux d'erreurs réel n'est affiché par aucune capture ; pour le mesurer, il faut rejouer sur 17:00 à 17:11 : `sum(rate(traefik_service_requests_total{service="rag@file",code=~"5.."}[1m])) / sum(rate(traefik_service_requests_total{service="rag@file",code!="429"}[1m]))`.

> **Rédacteur / Signature de la section** : miguel ferreira - Investigator

---

## 5. Actions de mitigation d'urgence et limites

- **Action de mitigation appliquée** : redémarrage du service gateway par le Mitigator à 17:10:31, trois secondes après l'observation `{service=~"gateway", level="ERROR"}`. Une seule action a été enregistrée.
- **Délai d'efficacité constaté** : les 5xx retombent à 0 vers 17:11, moins d'une minute après le redémarrage. Le SLI de disponibilité sur 8 min ne revient à 100 % que vers 17:19, à cause de sa fenêtre glissante (capture n°5).
- **Limites et effets de bord** : un redémarrage coupe les requêtes en cours et vide le cache d'embeddings conservé en mémoire par la gateway. Il ne traite pas la cause. Les leviers natifs de la passerelle (mode dégradé, délestage) n'ont pas été essayés, et le premier levier est intervenu 8 min 14 s après la déclaration, en tension avec la règle d'or du game day (mitiger d'abord, investiguer ensuite).

> **Rédacteur / Signature de la section** : boran yildiz - Mitigator

---

## 6. Cause racine prouvée par la télémétrie

- **Composant défaillant** : la gateway LLM ou sa liaison avec les backends, déclaré par l'IC à 17:18:26 puis complété à 17:19:25 (« Le lien entre la gateway et les backends était défaillant »).
- **Mécanisme de la panne** : non prouvé. Sont établis : des 5xx à l'entrée dès 17:00:16 ; des logs `ERROR` de la gateway en continu dès 17:00 ; un worker d'indexation qui cesse de réussir ses cycles sur la même période ; la fin des 5xx peu après le redémarrage de la gateway, sans toucher à Traefik. Ces éléments désignent la gateway comme point commun de `rag` et du worker, pas le mécanisme (lien coupé ou ralenti, état interne bloqué, faute injectée), car les messages d'erreur sont masqués.
- **Hypothèse complémentaire, non tranchée** : un problème au niveau de Traefik a pu contribuer à la panne. Les codes 502, 503 et 504 sont typiques d'un intermédiaire. En sa défaveur, le redémarrage de la seule gateway a rétabli le service, et le worker, qui n'appelle pas la gateway via Traefik, a été touché aussi. Pour trancher : comparer sur 17:00 à 17:11 les logs d'accès Traefik (échantillonnés selon l'équipe, ce qui complique l'analyse) aux 5xx de la gateway.
- **Requête de preuve** :
  ```logql
  {service=~"gateway", level="ERROR"}
  ```
  ```promql
  sum by (team, backend, code) (rate(gateway_requests_total{code=~"5.."}[1m]))
  ```
- **Résultat observé / Extrait** (capture n°4, Loki, heure locale UTC+1, soit 17:00 à 17:05 UTC) :
  ```text
  Total: error 182 / info 1.40K sur 15 min
  2026-12-03 18:05:55.882  ERROR  gateway
  2026-12-03 18:05:54.993  ERROR  gateway
  2026-12-03 18:05:52.217  ERROR  gateway
  ```

![Logs ERROR de la gateway dans Loki](captures/04-loki-gateway-error.png)

> **Rédacteur / Signature de la section** : miguel ferreira - Investigator - Validé par IC

---

## 7. Impact sur l'Error Budget

- **SLO de référence** : 99,5 % de disponibilité sur 30 jours, mesurée à l'entrée Traefik (`rag@file`, hors 429).
- **Budget d'erreurs total sur 30 jours** : 0,5 % de 43 200 minutes, soit 216 minutes d'indisponibilité à 100 %.
- **Budget d'erreurs consommé par l'incident** : environ 10,25 minutes (17:00:16 à 17:10:31) multipliées par le taux d'erreurs réel, estimé entre 85 % et 100 % (voir section 2), soit 8,7 à 10,3 minutes équivalentes, c'est-à-dire **4,0 à 4,8 % du budget mensuel**. Le burn rate correspondant est de 170 à 200 fois le rythme toléré, pour un seuil d'alerte à 14,4.
- **Conséquence pour le cycle de déploiement** : cet incident seul laisse plus de 95 % du budget ; la consommation du reste du mois n'est pas connue. Sans autre incident, pas de gel des déploiements, mais les actions P1 du plan ci-dessous passent avant les travaux de fonctionnalités.

> **Rédacteur / Signature de la section** : boran yildiz - Mitigator

---

## 8. Plan d'actions correctives et préventives (Blameless)

| Action | Type (Prévention / Détection / Mitigation) | Priorité | Responsable proposé |
|---|---|---|---|
| Corriger les règles `job:traefik_errors:ratio_rate8m` et `ratio_rate40s` (parenthéser le numérateur, protéger le dénominateur) et ajouter un test promtool de non-régression (fait dans `as-code/`) | Détection | P1 | Équipe SRE |
| Rejouer sur 17:00 à 17:11 les requêtes 5xx par backend et les logs `ERROR` de la gateway, puis consigner le mécanisme exact de la panne | Prévention | P1 | IC et Investigator |
| Ne masquer dans Alloy que les motifs sensibles (clés `sk-nordel-*`, adresses e-mail) et non tout le champ `msg`, pour conserver les messages d'erreur | Détection | P1 | Équipe SRE |
| Élargir l'export Loki et Tempo à toute la durée de la session (13 dernières secondes pour Loki, période pré-incident pour Tempo) | Détection | P1 | Équipe plateforme Orion |
| Rédiger un runbook « 5xx totaux » : premier levier (mode dégradé, délestage ou redémarrage de la gateway) dans les 3 minutes suivant l'alerte | Mitigation | P1 | Mitigator et IC |
| Ajouter une alerte sur l'absence de générations réussies (TTFT p95 absent plus de 2 minutes) | Détection | P2 | Équipe SRE |
| Créer un panneau Grafana qui met côte à côte les 5xx par backend, l'âge du dernier cycle du worker et l'état de la gateway | Détection | P2 | Investigator |
| Ajouter une sonde de santé de la gateway qui appelle réellement un backend, avec redémarrage automatique en cas d'échec répété | Mitigation | P2 | Équipe Dev Orion |
| Rétablir `127.0.0.1` pour les ports publiés dans `compose/docker-compose.yml` (le diff les ouvre sur `0.0.0.0`) | Prévention | P2 | Équipe SRE |
| Aligner la configuration active et le dépôt, et décider si les logs Traefik doivent rester échantillonnés | Prévention | P2 | Équipe SRE |

> **Rédacteur / Signature de la section** : julien zeybel - boran yildiz - miguel ferreira

---

## 9. Transposition sur Kubernetes

```text
Gateway, rag et worker seraient des Deployments ; un ServiceMonitor découvrirait leurs pods par labels et chaque série porterait namespace et pod.
Un PrometheusRule porterait les règles d'enregistrement corrigées et l'alerte de burn rate 14,4 fois sur 8 min et 40 s, appliquées sans redémarrer Prometheus.
Une readinessProbe qui appelle réellement un backend retirerait la gateway du Service dès le premier échec, au lieu de laisser passer les requêtes en 5xx.
Une livenessProbe la redémarrerait sans intervention humaine, ce qui remplacerait l'action manuelle de 17:10:31 ; un HPA ne servirait pas ici, la panne n'étant pas liée à la charge.
La corrélation se ferait par les métadonnées Kubernetes (namespace, pod, container) ajoutées aux logs par Alloy et aux métriques par le ServiceMonitor.
```

- **Manifeste associé** : `as-code/k8s/prometheus-rule.yaml` (règles d'enregistrement corrigées, alerte de burn rate, alerte de fraîcheur du worker) et `as-code/k8s/service-monitor.yaml` (collecte de la gateway).

> **Rédacteur / Signature de la section** : boran yildiz - Mitigator

---

## Annexe : captures d'écran du Game Day

Les captures Grafana et Loki sont en heure locale (UTC+1) : 18:00 y correspond à 17:00 UTC. L'interface Prometheus est en UTC.

![Erreurs 5xx par équipe et backend](captures/01-grafana-erreurs-5xx.png)
*Capture n°1 : erreurs 5xx par équipe et backend (Grafana).*

![Alertes Prometheus en FIRING](captures/02-prometheus-alertes-firing.png)
*Capture n°2 : `OrionSLODisponibiliteBurnRatePage` et `OrionWorkerFraicheurIndexationTicket` en FIRING.*

![Tableau RED de la gateway](captures/03-grafana-red-gateway.png)
*Capture n°3 : tableau RED de la gateway.*

![Tableau des SLO](captures/05-grafana-slo.png)
*Capture n°5 : SLI de disponibilité, burn rate, latence, qualité.*

![Fraîcheur du worker](captures/06-prometheus-fraicheur-worker.png)
*Capture n°6 : `(time() - worker_last_success_timestamp_seconds) > 120`.*

![Expression de l'alerte de burn rate](captures/07-prometheus-expression-burn-rate.png)
*Capture n°7 : expression de l'alerte et valeur de `job:traefik_errors:ratio_rate8m` (une notification étrangère à l'exercice a été masquée).*
