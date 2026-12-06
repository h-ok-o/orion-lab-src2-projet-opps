# Observabilité « as code » : Orion (Game Day du 3 décembre 2026)

Ce dossier suit l'arborescence du gabarit `gabarits/as-code/`.

```text
as-code/
├── README.md                    # Ce fichier : arbitrages d'ingénierie et réserves
├── rules/
│   ├── recording-rules.yml      # SLI (ratios d'erreurs 8 min / 40 s, latence p95, qualité)
│   └── alerting-rules.yml       # Burn rate, latence, qualité, quotas, trafic, fraîcheur worker, capacité
├── tests/test_rules.yml         # 5 scénarios promtool
├── dashboards/
│   ├── red-overview.json        # Dashboard RED de la gateway (provisionné dans le dépôt)
│   └── slo-latency-quality.json # Dashboard SLO (disponibilité, burn rate, latence, qualité)
├── alloy/config.alloy           # Masquage et ingestion Loki, trace OTLP vers Tempo
└── k8s/                         # Transposition Prometheus Operator
    ├── prometheus-rule.yaml
    └── service-monitor.yaml
```

## 1. Validation locale

```bash
docker run --rm -v "$(pwd)/rules:/rules" prom/prometheus:v3.13.5 \
  promtool check rules /rules/recording-rules.yml /rules/alerting-rules.yml

docker run --rm -v "$(pwd)/rules:/rules" -v "$(pwd)/tests:/tests" prom/prometheus:v3.13.5 \
  promtool test rules /tests/test_rules.yml
```

**État de la validation** : les fichiers YAML ont été relus et leur syntaxe vérifiée, mais `promtool` n'était pas disponible là où ce dossier a été rédigé. Les deux commandes ci-dessus doivent être exécutées avant la remise ; les valeurs attendues des tests ont été calculées à la main.

## 2. Corrections apportées au diff du Game Day

1. **Ratio d'erreurs faux (corrigé).** Les règles `job:traefik_errors:ratio_rate8m` et `ratio_rate40s` s'écrivaient `sum(rate(5xx)) or vector(0) / sum(rate(hors 429))`. En PromQL, `/` est prioritaire sur `or` : l'expression renvoyait le **débit** de 5xx en req/s, pas un ratio. Les trois captures du Game Day qui s'appuient sur ces règles (SLI de disponibilité, burn rate, requête de l'alerte) affichaient donc environ 0,56, soit un débit, lu comme « 56 % ». Le numérateur est maintenant parenthésé et le dénominateur protégé par `clamp_min`. Le test 2 sert de non-régression : avec l'ancienne règle il obtiendrait 1 au lieu de 0,2. L'alerte se déclenchait malgré tout, car 0,075 dépassait déjà le seuil de 0,072 dès 17:01:30 ; avec un vrai ratio, elle aurait simplement tiré sur un taux d'erreurs réel.
2. **Annotations ajoutées** à `OrionWorkerFraicheurIndexationTicket` (le diff n'en avait pas).
3. **Non repris** : les changements de `compose/docker-compose.yml` qui publient Traefik, Prometheus, Alertmanager, Grafana et la console sur `0.0.0.0` (le README du lab impose `127.0.0.1`) : à rétablir avant la remise. Les ajouts OpenTelemetry (Lab 3) et `rca/prompt.py` (Lab 4b) ne relèvent pas du dossier as-code.
4. **Non repris** : le correctif de `span-metier/span_metier.py`, dont les lignes 283 à 286 du diff commencent par `++` : le fichier contiendrait des `+` littéraux et ne serait pas du Python valide. À vérifier.
5. **Manquant** : `dashboards/logs-investigation.json` (aucun tableau de bord Loki n'existe dans le dépôt). À exporter depuis Grafana (Share, Export, Export for sharing externally) après l'avoir construit.

## 3. Justifications d'ingénierie

### Arbitrage 1 : objectif de SLO recommandé pour Nordel

- **Objectif cible recommandé** : 99,5 % de disponibilité sur 30 jours mobiles, soit un budget de 216 minutes par mois.
- **Justification** : Orion est un outil interne utilisé par trois équipes en heures ouvrées. À 99,9 % (43 minutes par mois), un seul incident comme celui du Game Day (environ 10 minutes) consommerait près d'un quart du budget et imposerait une astreinte 24/7 disproportionnée. À 99 % (432 minutes), plus de 7 heures d'indisponibilité par mois seraient acceptées, ce qui est trop pour un assistant intégré au travail quotidien du Support. 99,5 % protège l'usage en journée sans astreinte permanente.
- **Choix des fenêtres** : le lab utilise 8 min / 40 s au facteur 14,4. Le rapport fenêtre longue / fenêtre courte (12) est celui de la recommandation du Google SRE Workbook pour la page rapide (1 h / 5 min au facteur 14,4, soit 2 % du budget mensuel en 1 h). En production, il faudrait ajouter la page lente (6 h / 30 min au facteur 6, soit 5 % du budget) et le ticket (3 j / 6 h au facteur 1). Les fenêtres de 8 min / 40 s servent la démonstration en salle et réagissent en moins de deux minutes, mais elles sont plus bruyantes qu'en production, d'où la garde de volume (au moins 10 requêtes hors 429 sur 40 s) et `keep_firing_for: 2m`.

### Arbitrage 2 : cardinalité des labels et flux Loki (budget de 1 000 flux)

- **Labels indexés** : `container` et `compose_service` (issus de la découverte Docker), `service`, `team`, `level`, `version`, `outcome`, `embed_model`.
- **Champs relégués en structured metadata** : `ts`, `trace_id`, `span_id`, `msg`, `docs`, `tokens_in`, `tokens_out`, `ttft_ms`, `cycle_id`, `document`, `docs_processed`, `duration_ms`, `top_score`, `latency_ms`.
- **Respect du budget** : `container` et `compose_service` sont en correspondance 1 pour 1 avec `service`, ils ne multiplient pas les flux. Borne haute pour les services qui émettent du JSON : 4 services (`gateway`, `rag`, `worker`, `llm-sim`) × 4 valeurs de `team` (`support`, `rh`, `dev`, vide) × 3 valeurs de `level` × 1 `version` × 3 valeurs d'`outcome` (surtout le worker) × 2 valeurs d'`embed_model` = 288 combinaisons, auxquelles s'ajoutent une dizaine de conteneurs non JSON. Le total reste très inférieur à `max_global_streams_per_user: 1000` (`config/loki/loki.yaml`). Les identifiants uniques (`trace_id`, `span_id`) restent hors des labels.

### Arbitrage 3 : politique de masquage et confidentialité

- **Motifs masqués à la source** : trois `stage.replace` avant l'extraction JSON, sur les clés `"msg"`, `"api_key"` et `"user_email"` (expression `"clé"\s*:\s*"([^"]*)"`, groupe capturé remplacé par `[REDACTED]`). Le masquage porte sur le **nom du champ**, pas sur le motif de la valeur.
- **Conservation des prompts** : seules les métadonnées sont conservées (tokens, identifiants de documents, score, latences). Le texte des questions n'est pas stocké, ce qui réduit le risque de fuite de données personnelles (RH en particulier).
- **Limite constatée pendant le Game Day** : masquer tout le champ `msg` supprime aussi les messages d'erreur. Sur la capture Loki n°4, les 182 lignes `ERROR` de la gateway affichent `msg=[REDACTED]` : on prouve qu'elles existent, pas ce qu'elles disent. Amélioration proposée, non appliquée dans `config.alloy`, à tester dans Loki avant adoption :

```alloy
// À la place du masquage complet de "msg" : masquer uniquement les motifs sensibles
stage.replace {
  expression = `(sk-nordel-[A-Za-z0-9_-]+)`
  replace    = "[REDACTED_KEY]"
}
stage.replace {
  expression = `([A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,})`
  replace    = "[REDACTED_EMAIL]"
}
```

## 4. Dashboards

Les deux fichiers JSON sont ceux provisionnés par le dépôt (`config/grafana/dashboards/`) : le diff du Game Day ne les modifie pas. Les panneaux de disponibilité et de burn rate lisent `job:traefik_errors:ratio_rate8m` et `ratio_rate40s` : ils affichaient un débit déguisé en pourcentage tant que la règle n'était pas corrigée.
