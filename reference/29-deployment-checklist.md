# Checklist de déploiement SI-RIE · PDL, Incidents et ACL

Cette liste accompagne les douze étapes du [guide de déploiement](../README.md).
Chaque étape mène aux commandes et aux paramètres détaillés du guide. Le mode
`external` raccorde les moteurs PDL et Incidents et le portail NiceGUI aux
services existants du SI. Open WebUI tourne sur le poste utilisateur.

Dans NiceGUI, les cases servent de repères. Pour consigner l’avancement et les
preuves, télécharger cette page en Markdown et cocher les cases dans une copie
de travail conservée sur le SI. Noter pour chaque étape la date, le responsable,
le résultat et la référence de la preuve. Les paramètres internes et les secrets
sont conservés par les canaux prévus par le SI.

## Avant la séance

**Objectif** Réunir les personnes, les droits et les éléments qui permettent d’installer et de vérifier les deux usages.

- [ ] Confirmer l’environnement, l’hôte Ubuntu, l’architecture, la fenêtre et le périmètre. Nommer le déployeur, l’exploitant et les validateurs métier et ACL.
- [ ] Obtenir l’archive approuvée, son SHA-256 et le reçu de livraison. Vérifier que les références par digest de l’image moteur commune et du portail NiceGUI correspondent à ce paquet et à l’architecture cible. Confirmer l’image Open WebUI et l’adaptateur OAuth sur le poste pilote.
- [ ] Faire compléter la [fiche de raccordement](26-si-connection-sheet.md). Faire confirmer les accès à la registry, à OpenSearch, à VictoriaMetrics, à LDAPS, à ITSM-NG et à Albert selon les flux de chaque service, ainsi que les CA, proxys, URL HTTPS et callbacks OAuth. Prévoir le test des flux depuis Ubuntu, les conteneurs et le poste selon leur rôle.
- [ ] Faire valider les fichiers Incidents, la provenance du snapshot des tickets courants, les champs et mappings PDL proposés et les droits initiaux par index ou source. Préparer les fichiers d’accès séparément.
- [ ] Préparer les comptes de recette administrateur LDAP, lecteur interne, externe et non classé, et les accès ITSM individuels nécessaires. Faire confirmer les droits attendus pour chacun, la granularité souhaitée et le modèle Albert disponible avec un compte Open WebUI ordinaire.
- [ ] Écrire deux demandes métier complètes avec période, fuseau et résultat de référence, puis préparer les refus attendus et les règles à rétablir. Prévoir l’emplacement privé de sauvegarde et l’instance qui restera active après l’essai de restauration.

**À vérifier** Chaque valeur manquante ou cas restant à confirmer a un responsable.
[Préparation et distribution](../README.md#avant-de-commencer) · [Publication des images](27-development-and-images.md#publier-dans-la-registry-approuvée)

## 1. Identifier le serveur Ubuntu

**Objectif** Vérifier que le terminal SSH est ouvert sur l’hôte prévu et que le déployeur dispose de ses droits.

- [ ] Dans le terminal Ubuntu, exécuter `whoami`, `hostname`, `cat /etc/os-release`, `uname -m`, `python3 --version` et `sudo id -u`.
- [ ] Définir `RIE_SI` avec le dossier de raccordement reçu. Vérifier son existence et son accès avec `ls -ld "$RIE_SI"`.

**À vérifier** Hôte et architecture conformes à la fiche, Python 3.10 ou plus, `sudo id -u` égal à `0`, dossier présent. [Commandes de l’étape 1](../README.md#1-identifier-ubuntu-et-vérifier-le-si-existant)

## 2. Vérifier et extraire l’archive

**Objectif** Partir de la livraison approuvée et repérer le dossier des sources qui servira pour les commandes suivantes.

- [ ] Depuis le dossier de réception, définir `RIE_ARCHIVE` avec le nom du paquet approuvé et vérifier `sha256sum -c "$RIE_ARCHIVE.sha256"`. Comparer l’origine et la référence à celles du reçu.
- [ ] Choisir un dossier neuf `RIE_SOURCES`, y extraire le paquet puis entrer dans `"$RIE_SOURCES/rie-delivery"`. Exécuter `python3 deploy/ubuntu/verify_delivery.py .`.

**À vérifier** Archive `OK`, `passed: true`, `source.dirty: false`, commit et empreinte du manifeste conformes au reçu. [Commandes de l’étape 2](../README.md#2-vérifier-et-extraire-le-paquet)

## 3. Choisir l’instance, le mode et l’administrateur

**Objectif** Définir la destination de la configuration et l’identité qui administrera les droits du PoC.

- [ ] Définir `RIE_INSTANCE` avec un dossier privé neuf hors des sources et `RIE_MODE=external`.
- [ ] Définir `RIE_ADMIN_LDAP` avec l’identifiant LDAP habilité à administrer le PoC. Identifier séparément le compte Unix du déployeur et le compte technique lecteur LDAP.

**À vérifier** Le chemin, le mode et l’administrateur correspondent à la fiche. [Commandes de l’étape 3](../README.md#3-choisir-instance-mode-et-administrateur)

## 4. Contrôler Docker, la registry et le disque

**Objectif** Préparer le démarrage des images approuvées et le stockage des données d’exploitation.

- [ ] Exécuter `sudo docker version` et `sudo docker compose version`. Relever la racine Docker avec `sudo docker info --format '{{.DockerRootDir}}'`.
- [ ] Contrôler avec `df -h` l’espace prévu pour les images, les rapports et les sauvegardes. Si la registry exige une authentification, remplacer le marqueur par son hôte approuvé dans `sudo docker login REPLACE_REGISTRY_HOST`.

**À vérifier** Docker et Compose répondent, la capacité a été confirmée et l’accès à la registry est préparé pour le téléchargement. [Commandes de l’étape 4](../README.md#4-vérifier-les-prérequis)

## 5. Préparer l’instance privée

**Objectif** Créer les fichiers privés du PoC et activer le portail pour la recette.

- [ ] Depuis les sources et sur la destination neuve, préparer le parent de l’instance puis exécuter les commandes suivantes dans l’ordre.

  ```sh
  sudo python3 deploy/ubuntu/manage.py prepare "$RIE_INSTANCE" --mode "$RIE_MODE"
  sudo python3 deploy/ubuntu/manage.py configure-ui "$RIE_INSTANCE" --enable-demo-ui
  sudo stat -c '%a %n' "$RIE_INSTANCE" "$RIE_INSTANCE/secrets" "$RIE_INSTANCE/.env"
  ```

**À vérifier** Mode `external` et permissions `700`, `700`, `600` pour les trois chemins respectifs. Conserver les clés générées de cette instance. [Commandes de l’étape 5](../README.md#5-préparer-linstance-privée)

## 6. Préparer et importer le raccordement avec NiceGUI

**Objectif** Enregistrer les connexions aux services du SI et les droits initiaux validés.

- [ ] Sur le poste, préparer les fichiers à déposer dans le navigateur, `ldap-ca.crt`, `incidents-corpus.json`, `metric-mapping.json`, `itsm-tickets.json` et, s’il est fourni, `ca-sources.pem`. Vérifier que le snapshot des tickets porte sa provenance.
- [ ] Sur Ubuntu, récupérer l’image NiceGUI approuvée et lancer `manage.py deployment-ui --image "$RIE_SETUP_IMAGE"` avec `sudo` et Python. Dans un second terminal sur le poste, ouvrir le tunnel SSH loopback vers le port 18091. Ouvrir `/deployment` sur ce port avec le navigateur.
- [ ] Suivre les cinq écrans **Cible et images**, **Annuaire LDAP**, **Sources et droits initiaux**, **Albert et Open WebUI**, puis **Fichiers, vérification et export**. Reporter la politique approuvée et remettre une source à **Interdit à tous** si c’est l’attendu, y compris pour un administrateur.
- [ ] Confirmer la revue avec les responsables, cliquer sur **Vérifier le dossier**, puis télécharger `rie-connection.zip` dans un emplacement privé. Arrêter l’assistant temporaire et son tunnel. Transférer le ZIP exact vers Ubuntu avec des permissions privées.
- [ ] Sur Ubuntu, importer le ZIP avec `sudo python3 deploy/ubuntu/manage.py configure-connection "$RIE_INSTANCE" --input "$HOME/deploy/rie-connection.zip"`. Installer les fichiers privés du lecteur LDAP, d’OpenSearch, de VictoriaMetrics et d’Albert avec `install -m 600` aux chemins du guide.
- [ ] Si un alias multi-index est requis, vérifier que l'image moteur inclut le correctif de r13. Compléter `config/pdl.yaml` et les ACL physiques après l’import, ou pendant la préparation manuelle. Comparer les membres visibles par le lecteur à la référence administrateur. [Configuration des alias PDL](02-configuration.md#configurer-le-pdl-sur-des-alias-multi-index)

**À vérifier** NiceGUI affiche **Préparation locale vérifiée**, l’import retourne `prepared: true`, et les secrets sont en place. Les connexions effectives sont vérifiées après démarrage. [Commandes, tunnel et chemins de l’étape 6](../README.md#6-préparer-le-raccordement-avec-nicegui)

## 7. Valider et démarrer les services

**Objectif** Démarrer les deux moteurs et NiceGUI avec la configuration relue et les images approuvées.

- [ ] Depuis Ubuntu, poursuivre commande par commande après chaque succès.

  ```sh
  sudo python3 deploy/ubuntu/manage.py validate "$RIE_INSTANCE"
  sudo python3 deploy/ubuntu/manage.py pull "$RIE_INSTANCE"
  sudo python3 deploy/ubuntu/manage.py up "$RIE_INSTANCE"
  sudo python3 deploy/ubuntu/manage.py status "$RIE_INSTANCE"
  ```

**À vérifier** `pdl`, `incidents` et `portal` sont `healthy` et utilisent les images attendues. La tâche d’initialisation peut se terminer avec le code `0`. En cas d’écart, relever l’erreur et les journaux du service concerné. [Commandes de l’étape 7](../README.md#7-valider-récupérer-les-images-et-démarrer)

## 8. Approuver le catalogue PDL

**Objectif** Relier chaque concept métier au bon champ et ouvrir les sources PDL convenues.

- [ ] Ouvrir le tunnel SSH du portail depuis le poste. Avec le compte LDAP administrateur, ouvrir **Mappings PDL → Actualiser les sources**, puis choisir les index découverts ou importer la proposition YAML/JSON remise.
- [ ] Faire vérifier par le métier les champs, les valeurs et le sens des relations d’identité. Vérifier la proposition, justifier l’enregistrement puis ouvrir, examiner et approuver chaque revue requise.
- [ ] Pour un alias PDL configuré, faire approuver le mapping de chaque index physique membre.
- [ ] Sur Ubuntu, exécuter `sudo python3 deploy/ubuntu/manage.py check "$RIE_INSTANCE" --username "$RIE_ADMIN_LDAP"` après les approbations.

**À vérifier** Mappings requis actifs, index couverts conformes à la fiche et contrôle `ready`. Une proposition `pending` attend encore sa revue. [Tunnel et commandes de l’étape 8](../README.md#8-revoir-et-approuver-les-mappings-pdl)

## 9. Raccorder les précédents ITSM-NG

**Objectif** Permettre la recherche des solutions historiques avec les droits de chaque utilisateur.

- [ ] Préparer `itsm-history-candidate.json` avec les URL réelles de l’API et du portail, le fuseau confirmé et le raccordement du SI. Installer l’App-Token si le responsable ITSM l’exige.
- [ ] Avec `manage.py itsm-user`, associer chaque titulaire autorisé à son propre accès ITSM. Appliquer le raccordement avec `configure-itsm-history`, puis valider, recharger le PoC et exécuter `check`.
- [ ] Identifier le responsable et la fréquence de mise à jour du snapshot des tickets courants. Le connecteur API sert à lire les précédents historiques.

**À vérifier** `ready` et `incidents_itsm-ng-history: ok` lorsque cet historique est prévu. Le précédent et ses restrictions seront vérifiés à l’étape 11. [Commandes de l’étape 9](../README.md#9-raccorder-les-précédents-itsm-ng)

## 10. Activer OAuth et configurer le poste Open WebUI

**Objectif** Donner aux utilisateurs pilotes un accès personnel aux deux modèles du PoC.

- [ ] Sur Ubuntu, relire `oauth-candidate.json` avec les URL HTTPS des moteurs et les callbacks exacts du client. L’appliquer avec `configure-client-auth`. Exécuter `validate`, `up`, puis `check`. Vérifier les flux depuis le navigateur et le serveur Open WebUI du poste.
- [ ] Sur le poste, vérifier la version et l’adaptateur approuvés. Si une mise à jour est prévue, sauvegarder les réglages et données du client avant le changement d’image. Vérifier le modèle relais Albert avec un compte Open WebUI ordinaire.
- [ ] Avec l’administrateur du client local, exécuter `deploy/openwebui/configure.py` avec les deux URL MCP, l’URL du client et l’ID complet du relais. Faire d’abord le `--dry-run`, puis appliquer la configuration et conserver le chemin de sauvegarde affiché.
- [ ] Depuis le compte Open WebUI ordinaire, ouvrir successivement **Autoriser PDL** et **Autoriser Incidents**. Pour chaque source, vérifier l’identité LDAP personnelle affichée.

**À vérifier** `configured: true`, puis autorisations personnelles actives et modèles **SI-RIE — PDL** et **SI-RIE — INCIDENTS** visibles. [Commandes serveur, poste et liens OAuth de l’étape 10](../README.md#10-connecter-nicegui-et-open-webui-local)

## 11. Jouer la recette PDL, Incidents et ACL avec Albert

**Objectif** Comparer les résultats métier et les décisions d’accès aux attendus validés sur le SI.

- [ ] Dans Open WebUI, poser la demande PDL préparée puis comparer le résultat à la requête exécutée dans OpenSearch. Jouer la clarification sur une période manquante et la relance dans le même fil. Tester le rapprochement et la restriction à une famille si prévus.
- [ ] Si un alias multi-index est utilisé, comparer la recherche et le comptage à OpenSearch, rejouer avec un compte aux droits incomplets, puis traiter l’ajout d’un index dans le périmètre de recette. [Étapes de validation alias](04-pdl.md#rechercher-via-un-alias-opensearch-multi-index)
- [ ] Exécuter le diagnostic Incidents sur la période de référence. Comparer les cinq mesures attendues, la couverture, les logs, le ticket courant et les précédents accessibles. Distinguer résolution technique, clôture du ticket et éventuelles hypothèses. Vérifier les appels Albert prévus et leurs modèles.
- [ ] Répéter les lectures dans des sessions distinctes selon les profils prévus. Comparer les index visibles, la lecture autorisée, les refus et les droits d’administration. Les refus attendus doivent préserver la confidentialité des preuves et des sources.
- [ ] Pour **Mesures VictoriaMetrics** et **Tickets et suivi ITSM**, jouer séparément le retrait et le rétablissement sur les sources de recette convenues. Relever chaque règle initiale et sa révision. Après le passage à `blocked`, puis après rétablissement, renvoyer la même demande complète dans les mêmes fils. Vérifier les refus, y compris administrateur, puis des résultats frais pour les seuls comptes autorisés. Comparer les droits natifs ITSM avec deux titulaires si l’historique est inclus.
- [ ] Consigner le texte envoyé, le profil, la période et son fuseau, le `request_id`, le résultat attendu et observé, les appels Albert et les écarts. Comparer avec NiceGUI lorsque cette lecture fait partie du cas.

**À vérifier** Les validateurs métier et ACL signent les cas réussis et consignent les cas échoués ou encore à jouer. [Déroulé de l’étape 11](../README.md#11-jouer-les-deux-uc-et-leurs-acl-avec-albert) · [Textes à préparer pour le SI réel](26-si-connection-sheet.md#textes-open-webui-à-préparer-pour-le-si-réel)

## 12. Vérifier la reprise et transmettre l’exploitation

**Objectif** Prouver qu’une instance peut être sauvegardée, restaurée et remise aux utilisateurs avec les bons droits.

- [ ] Relever `status`, `check`, les journaux PDL et Incidents et l’espace avec `storage`. Préparer la destination privée de sauvegarde et planifier l’arrêt des services du PoC.
- [ ] Suivre dans l’ordre `stop`, `backup --output "$RIE_BACKUP"`, `up` et `check`. Relever le reçu et l’empreinte du manifeste. En cas d’échec de la sauvegarde, corriger ou remettre explicitement l’instance en service avec `up` et `check`.
- [ ] Restaurer d’abord vers une destination neuve avec `restore "$RIE_RESTORED" --backup "$RIE_BACKUP"`. Après réussite, arrêter l’originale pour libérer ses ports, démarrer la copie et exécuter `check` sur celle-ci.
- [ ] Comparer les mappings, la révision ACL et les autorisations. Réappliquer les révocations postérieures à la sauvegarde avant remise en service. Rejouer une demande fraîche par UC et un refus avec les identités prévues, puis noter quelle instance reste active.
- [ ] Transmettre le compte rendu avec la version et les digests, les chemins privés référencés, les cas et preuves, les points ouverts, les responsables et leurs échéances. Indiquer séparément l’état de l’installation technique, de la recette métier et ACL, et de la reprise.

**À vérifier** Restauration réelle sur la copie, contrôles et deux usages rejoués, refus conforme, sauvegarde remise à l’exploitant et décision de réception consignée. [Commandes de l’étape 12](../README.md#12-vérifier-lexploitation-et-consigner) · [Retour arrière](07-operations.md#mettre-à-jour-et-revenir-à-létat-sauvegardé) · [Compte rendu de réception](14-si-rie-acceptance.md#compte-rendu-à-compléter-sans-résultat-prérempli)
