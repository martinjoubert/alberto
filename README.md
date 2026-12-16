# PDL, Incidents et contrôle des accès · R14.2

[Télécharger les sources](releases/r14.2/alberto-si-rie-r14.2.tar.gz) · [Télécharger l’empreinte SHA-256](releases/r14.2/alberto-si-rie-r14.2.tar.gz.sha256)

La R14.2 est prête pour la recette interne. La configuration se fait par fichiers. Le portail NiceGUI de la R13 ne fait plus partie de cette procédure.

1. Télécharger les deux fichiers ci-dessus dans le même dossier.
2. Vérifier l’empreinte et extraire l’archive avec les commandes ci-dessous.
3. Lire le README extrait, puis importer **le contenu** du dossier dans le projet GitLab interne. Vérifier que le Dockerfile, .gitlab-ci.yml et .dockerignore sont à sa racine. Conserver les fichiers cachés, dont platforms/ansible/.env.example.
4. Suivre les étapes du README, puis les conversations de RECETTE.md. Le SI construit les images dans sa CI et fournit la configuration privée au déploiement.

La vérification de l’empreinte doit réussir avant l’extraction.

~~~sh
sha256sum -c alberto-si-rie-r14.2.tar.gz.sha256 && tar -xzf alberto-si-rie-r14.2.tar.gz
~~~

[Livraisons](releases/README.md) · [Guide de la R13 pour les installations existantes](https://github.com/martinjoubert/alberto/blob/bb2c590d69cdc9c5e3a883197c0749a588ae005e/README.md)
