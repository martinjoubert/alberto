# PDL, Incidents et contrôle des accès · R14.3

[Télécharger les sources](releases/r14.3/alberto-si-rie-r14.3.tar.gz?raw=true) · [Empreinte SHA-256](releases/r14.3/alberto-si-rie-r14.3.tar.gz.sha256?raw=true)

La R14.3 ajoute un contrôle des fichiers `.env` du serveur et des postes Open WebUI. Le déploiement se fait sans `sudo`. Pour travailler sans Internet, le SI fournit les deux images de base et les 37 paquets Python décrits dans le README de l’archive.

1. Transférer les deux fichiers ci-dessus dans le même dossier par le canal autorisé par le SI.
2. Depuis ce dossier sous Linux, vérifier l’empreinte avant l’extraction.

   ~~~sh
   sha256sum -c alberto-si-rie-r14.3.tar.gz.sha256 && tar -xzf alberto-si-rie-r14.3.tar.gz
   ~~~

3. Lire `alberto-si-rie-r14.3/README.md`. Pour mettre à jour une instance existante, commencer par **Maintenance**.
4. Importer **le contenu** du dossier extrait à la racine du projet GitLab interne, y compris les fichiers cachés. Vérifier la présence de `Dockerfile`, `.gitlab-ci.yml`, `.dockerignore`, `platforms/ansible/.env.example` et `deploy/openwebui/.env.example`.
5. Suivre le README pour construire les images en CI et configurer les services. Valider ensuite les accès et les deux parcours avec `RECETTE.md`.

[Livraisons et versions précédentes](releases/README.md)
