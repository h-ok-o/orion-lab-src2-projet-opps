# Journal d'Usage des Assistants IA — Livrable Projet (1 Page)

*Ce document consigne et analyse avec esprit critique l'usage des assistants IA au cours des labs et du Game Day.*

---

## 1. Assistants utilisés et périmètre d'usage

| Outil / Modèle | Interface | Périmètre | Rôle confié |
|---|---|---|---|
| Claude (Sonnet 5.5) | Application Claude (agent avec shell) | **Après** le Game Day : co-rédaction du post-mortem, du dossier `as-code/`, de ce journal | Lecture de l'archive d'export, des captures et du dépôt ; correction des règles PromQL ; tests promtool |
| `[Orion RCA (qwen3:1.7b)]` | CLI local (`make rca`) | Game Day (incident en direct) | usage uniquement pendant les labs |

L'assistant Claude n'a pas servi pendant l'incident : il n'a vu que l'archive d'export, sept captures et le dépôt.

---

## 2. Tableau de bord des interactions et détection d'erreurs

| Contexte / Question posée | Apport réel de l'assistant | Erreur, hallucination ou limite constatée | Méthode de vérification humaine |
|---|---|---|---|
| Taux d'erreurs de l'incident | A d'abord chiffré 100 % d'erreurs depuis une série qui n'existe pas dans le dépôt, puis 55 % depuis le ratio Traefik | Les deux chiffres étaient faux (la série citée n'existait pas) : la règle `A or vector(0) / B` renvoie un débit (req/s) et non un ratio, car `/` est prioritaire sur `or` | Question du groupe sur l'origine de la métrique, relecture de la règle, test promtool de non-régression |
| Preuve des logs d'erreur | A écrit qu'aucun log `ERROR` n'existait | Il ne regardait que l'export, tronqué ; la capture Loki montre 182 erreurs | Le groupe a fourni la capture, vérifiée ligne à ligne |
| Déclaration de la cause racine | A d'abord parlé de quatre déclarations | Faux : une déclaration à 17:18:26, des doublons à 17:18:31, une version avec LogQL à 17:19:25 | Relecture de `timeline.md` |
| Masquage Alloy | A repris la configuration du diff | `stage.replace` masque tout le champ `msg` : les messages d'erreur disparaissent des logs | Capture Loki (`msg=[REDACTED]`) ; action P1 au post-mortem |

---

## 3. Analyse critique de l'outil de diagnostic local (`make rca`) au Game Day

- **Hypothèses générées par le modèle local** : `[Rang 1 : composant, cause, confiance]` ; `[Rang 2 : composant, cause, confiance]` — *non renseignées : les sorties de `make rca` ne figurent pas dans l'archive fournie.*
- **Pertinence et exactitude** : `[À comparer avec la cause déclarée : lien gateway – backends]`
- **Qualité des requêtes de preuve suggérées** : `[La requête du catalogue donnait-elle la preuve ?]`
- **Ressources et temps de réponse** : `[Durée de make rca en secondes, bail de suspension du routage]`

---

## 4. Bilan réflexif : forces et limites de l'IA en exploitation SRE

```text
L'assistant a accéléré la lecture de gros volumes (export, dépôt, diff) et la rédaction structurée.
Il a aussi produit deux chiffres d'impact faux, tous deux plausibles, et n'a trouvé l'erreur que
parce qu'un membre du groupe a demandé d'où venait la métrique. Un chiffre d'incident doit être
recalculé par une requête rejouée sur la période, pas lu dans un panneau. Un export partiel
ne permet pas de conclure à une absence : il faut le dire, ou chercher la preuve ailleurs
(ici, la capture Loki). L'IA formule des hypothèses ; l'enquête outillée et les tests
(promtool) les confirment ou les réfutent. Le mécanisme exact de la panne reste non prouvé.
```
