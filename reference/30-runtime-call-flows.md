# PDL et Incidents · les appels à l’exécution

> Complément du [guide principal](../README.md) et des [diagrammes d’architecture](03-architecture.md).

**Version de référence** — archive Ubuntu r12 du 19 novembre 2026, commit
`1a497342ff7cb1ddc5263ac59b45de4559801354`.

## Lire les séquences

Le **diagramme de séquence** situe chaque appel sur une ligne de vie et se lit
de haut en bas. Les flèches pleines marquent les appels, les pointillés les
retours. Les cadres indiquent les branches possibles. Les noms de fonctions
permettent de retrouver l’implémentation dans le dépôt. Une flèche entre
composants Python peut rester dans le même processus.

Les schémas suivent les échanges depuis Open WebUI jusqu’à la réponse MCP.
Les chronologies de rejeu indiquent les appels effectivement observés sur
l’archive, avec des entrées fictives. Pour suivre une exécution réelle, le
`trace_id` et les relations parent-enfant des spans permettent de retrouver les
opérations instrumentées dans plusieurs services. Un span peut couvrir
plusieurs fonctions Python.

## PDL · de la question à la preuve OpenSearch

Le parcours présenté compte des événements sur une période explicite dans une
source PFS connue. Albert classe l’intention du tour puis propose un plan métier.
Python valide ce plan, construit la requête et rend la réponse depuis les
preuves. `render_result` est déterministe.

![Séquence PDL de l’entrée MCP au comptage et à la restitution Python](../assets/30-pdl-runtime-sequence.svg)

[Ouvrir le diagramme PDL en grand](../assets/30-pdl-runtime-sequence.svg) ·
[Source Mermaid](../sources/30-pdl-runtime-sequence.mmd) ·
[Flux et mappings PDL](04-pdl.md)

| Point du parcours | Code de la livraison |
| --- | --- |
| Entrée et cycle | `rie_agent/mcp_app.py` enregistre `investigate_pdl` dans `create_app`. `dinum_albert/dialogue.py` contient `Dialogue.run`, `Interpreter.__call__` et `StateStore`. |
| Plan | `RIEAgentService.investigate` appelle `ensure_fresh` et `catalog` avant `AlbertPlanner.propose`. `validate_proposal` vérifie les concepts, les opérateurs et le mapping, puis `compile_plan` produit le JSON de recherche. |
| Lecture | `ReadOnlyOpenSearch.search` et `_search` contrôlent le JSON, résolvent l’expression d’index si nécessaire et appellent `require_indices` avant le POST `_search`. |
| Restitution | `summarize` calcule le résultat et les limites. `_persist_report` utilise `render_result`. Au retour du service, `guard_result` masque les preuves et le plan si un refus a été constaté. `Dialogue._finish` peut émettre un jeton de reprise lié au sujet. |

Les fichiers `rie_agent/` se trouvent dans `use-cases/pdl/agentic-pdl/` et
`dinum_albert/` dans `core/albert-client/src/`.

### Branches du parcours PDL

| Situation | Appels et conséquence |
| --- | --- |
| Clarification du dialogue | `Dialogue.run` → `_reply` → `StateStore.issue` si un état est à conserver. Le service métier est appelé uniquement si le dialogue décide de traiter la demande. |
| Clarification du plan | `RIEAgentService.investigate` peut s’arrêter après `AlbertPlanner.propose`, par exemple quand les critères de recherche sont incomplets. La réponse structurée indique l’information attendue. |
| Reprise | `StateStore.read` restaure la demande et les précisions. Si la demande redevient exécutable, le plan est validé de nouveau et chaque lecture repasse par les ACL. |
| Index interdit | `require_indices` bloque avant la recherche de documents sur l’index visé. L’inventaire et la résolution d’index sont des opérations de métadonnées distinctes. |
| Résolution d’équipement | `prepare_lookup` vérifie les mappings. `resolve_equipment` enchaîne les recherches d’identité via `search_identity` puis les recherches de logs via `search`, selon les relations approuvées et les preuves obtenues. |
| Mapping à revoir | `create_review` crée une fiche à faire approuver. Le résultat `awaiting_human` retient la publication de la preuve métier. Des essais bornés sont possibles dans la branche de recherche de mapping. |

### Séquence supplémentaire avec le correctif multi-index de r13

Pour une recherche simple sur un alias configuré, le service appelle
`_query_alias`. La résolution et la validation précèdent la lecture de
documents. Le parcours Équipements utilise aussi `_expand_equipment_aliases`
et conserve les contraintes de l’alias sur chaque lecture d’identité ou de logs.
[Configuration et recette](04-pdl.md#rechercher-via-un-alias-opensearch-multi-index)

```mermaid
sequenceDiagram
    participant P as Service PDL
    participant L as Lecteur OpenSearch
    participant S as OpenSearch
    P->>L: resolve_alias(nom exact)
    L->>S: GET /_alias/nom-exact
    S-->>L: Membres physiques, filtres, routage
    L->>L: require_indices sur tous les membres
    alt Au moins un membre hors droit
        L-->>P: Refus de la demande
    else Tous les membres autorisés
        L-->>P: Composition de l’alias
        P->>P: Vérifier les mappings et compiler le plan commun
        alt Mapping absent ou incompatible
            P->>P: Arrêter la demande
        else Mappings actifs et compatibles
            P->>L: search_alias
            L->>S: POST _search sur les noms physiques vérifiés
            S-->>L: Résultat global
            L-->>P: Résultats et origine physique
        end
    end
```
| Réponse OpenSearch partielle | `summarize` relève le timeout ou les fragments OpenSearch en échec. La recherche nominale renvoie alors `partial` avec ses limites. |

### Six appels PDL observés

| Appel | Résultat observé | Appels Albert intention / plan | Recherches OpenSearch identité / logs |
| --- | --- | ---: | ---: |
| « Compte les refus PFS dans demo-alpha. » | `needs_clarification` après `period_clarification` | 1 / 0 | 0 / 0 |
| « Le 12 octobre 2026 de 08:00 à 09:00 UTC. » dans le même fil | `StateStore.read`, puis `success` avec 2 refus | 1 / 1 | 0 / 1 |
| Logs d’`edge-a` sur PFS, BB, PFAING et TACACS, même période | `prepare_lookup` → `resolve_equipment`, puis `success` avec 6 documents | 1 / 1 | 4 / 4 |
| « Uniquement TACACS pour ce même équipement, sur la même période. » | `StateStore.read`, puis `success` avec 2 documents | 1 / 1 | 4 / 1 |
| Comptage complet avec PFS bloqué par la politique | `PolicyStore.authorize` refuse après résolution de l’index. Résultat `denied` sans preuve ni DSL publié. | 1 / 1 | 0 / 0 |
| Appel sans identité, profil de test sans OAuth interactif | HTTP 403 à l’entrée. Le callable `investigate_pdl` n’est pas invoqué. | 0 / 0 | 0 / 0 |

## Incidents · des signaux à un diagnostic relu

Le parcours présenté porte sur un équipement et une période. Le service
rapproche des mesures VictoriaMetrics, des alertes ou tickets, des logs et des
fiches OpenSearch. Il calcule la couverture et les chronologies. Albert rédige
l’analyse à partir du dossier préparé par le service, puis effectue une
relecture factuelle avant publication.

![Séquence Incidents de l’entrée MCP aux lectures, à la rédaction et à la relecture](../assets/30-incidents-runtime-sequence.svg)

[Ouvrir le diagramme Incidents en grand](../assets/30-incidents-runtime-sequence.svg) ·
[Source Mermaid](../sources/30-incidents-runtime-sequence.mmd) ·
[Flux et contrats Incidents](05-incidents.md)

| Point du parcours | Code de la livraison |
| --- | --- |
| Entrée | `obs_poc/server.py` monte le serveur construit par `assistant_server`. Le callable Python `diagnose`, exposé en MCP sous `diagnose_observability`, passe par `IncidentAssistant.run` et `_run` dans `assistant.py`. |
| Dialogue | `_run` relit éventuellement `Continuations.read`, vérifie les deux droits d’index et les deux droits de ressource, appelle l’interpréteur puis utilise `_capture` et `context` pour encadrer la demande. |
| Lectures | Le callback `execute` de `server.py` appelle `Service.diagnose`. Le service revérifie les droits, valide la période et collecte `Sources.measurements`, `events`, `logs` et `documents`. Python appelle `aggregate` pour chaque série lue. |
| Synthèse | Après la collecte, `guard_result` bloque la synthèse si une lecture a été refusée. Sinon, `Service.synthesis` → `_synthesis` → `Service.call` pour la rédaction. Les contrôles locaux et le rendu provisoire précèdent le second `Service.call` pour la relecture. Le rapport final est rendu par `render`. |
| Retour | `Continuations.issue` conserve le contexte utile si la réponse est reprenable. `IncidentResult.model_validate` valide la forme de retour MCP. |

Les fichiers `obs_poc/` se trouvent dans `use-cases/incidents/observability-demo/`.

### Branches du parcours Incidents

| Situation | Appels et conséquence |
| --- | --- |
| Période ou équipement manquant | L’interpréteur peut renvoyer une clarification. Si `context` détecte des champs métier manquants, `Service.diagnose` peut formater la clarification avant toute lecture des quatre sources. |
| Reprise | `Continuations.read` → nouvelle vérification des droits → résolution des paramètres → nouvelle collecte si la demande est complète. Un suivi de statut peut réutiliser le contexte sans nouvelle classification Albert. |
| Index ou ressource interdits | `IncidentAssistant._run` refuse à son précontrôle avant l’interprétation du diagnostic et avant les lectures. `Service.diagnose` protège aussi l’entrée directe du service. |
| Source indisponible | Une erreur de source est enregistrée. Les lectures qui aboutissent restent exploitables avec les limites d’un résultat partiel. |
| Synthèse écartée | `_synthesis` peut déclencher une correction bornée des contraintes ou de la relecture, à partir des mêmes observations. L’échec final est signalé avec les faits disponibles. |

### Huit appels Incidents observés

| Appel | Résultat observé | Appels Albert intention / rédaction / revue | Lectures métriques / tickets / logs / fiches |
| --- | --- | ---: | ---: |
| « Diagnostique R1 le 28 septembre 2026 de 10h à 12h, heure de Paris. » | `ok`, synthèse générée et relue | 1 / 1 / 1 | 5 / 1 / 1 / 1 |
| Demande sans équipement ni période | `clarification`, jeton de reprise émis | 1 / 0 / 0 | 0 / 0 / 0 / 0 |
| Précision sur R1 et la période dans le même fil | `Continuations.read`, puis `ok` | 1 / 1 / 1 | 5 / 1 / 1 / 1 |
| « À midi, l’alerte était-elle résolue ? » | `ok`, réponse factuelle issue de la nouvelle collecte | 0 / 0 / 0 | 5 / 1 / 1 / 1 |
| Demande de diagnostic avec un compte externe sans les droits | `denied` au précontrôle de l’assistant | 0 / 0 / 0 | 0 / 0 / 0 / 0 |
| Demande visant R4, équipement hors du périmètre fictif | `error` à la validation métier | 1 / 0 / 0 | 0 / 0 / 0 / 0 |
| Tentative de reprise par une autre identité | `Continuations.read` refuse le jeton, résultat `error` | 0 / 0 / 0 | 0 / 0 / 0 / 0 |
| Nouvelle demande de synthèse dans le même fil | `ok`, collecte renouvelée et synthèse relue | 1 / 1 / 1 | 5 / 1 / 1 / 1 |

## Les deux frontières ACL

1. **Entrée HTTP** — `AccessMiddleware.__call__` utilise `AccessGate.authenticate`.
   Le jeton OAuth personnel est vérifié pour la ressource MCP, puis
   `Directory.lookup` retrouve l’identité stable et les groupes à jour. Une
   identité refusée arrête le traitement avant l’outil.
2. **Autorisation métier** — `require_indices` et `require_resources` utilisent
   `PolicyStore.authorize` et `authorize_resources`. PDL contrôle les index
   physiques consultés. Incidents contrôle d’emblée les index logs et documents
   ainsi que `incidents.metrics` et `incidents.tickets`. Le jeton de reprise
   reste un état de dialogue. Chaque appel doit présenter son identité et
   satisfaire les droits en vigueur.

Le code commun est dans `core/access-control/src/dinum_access/security.py`.
Voir [les règles et leur recette](06-acl.md).

## Méthode de vérification

Les 14 appels ont traversé le routage Streamable HTTP du SDK MCP 2.2.0
dans les applications ASGI de l’archive r12. Le rejeu utilise un transport
en mémoire. Le profilage Python a relevé les fonctions, leurs chemins source
et leurs relations d’appel. Les colonnes de lectures comptent les opérations
métier. Elles excluent la découverte et la résolution des index.

Les moteurs, contrôles et politiques de la livraison s’exécutent sur des
identités, réponses de modèle et corpus fictifs. PDL a utilisé une session de
test signée et Incidents un jeton utilisateur de test. L’annuaire est simulé.
Les 65 tests ciblés du même commit passent en complément. Le navigateur
Open WebUI, la délivrance OAuth interactive, le LDAP réel et les sources du
SI restent à vérifier via [la grille de recette](12-manual-acceptance.md).
