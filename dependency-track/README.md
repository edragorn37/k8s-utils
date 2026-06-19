# Dependency Track
Dependency track est un outils permettant de référencer toutes les depéendences d'une application à partir de l'importation d'un SBOM.
Ce SBOM sera ensuite analysé par dependency track afin de créer un arbre de dépendance et effectuer des analyse de CVE sur les différents composant.

## Installation
L'installation s'appui sur le docker compose officiel de l'éditeur. 
Seul l'ajout de trivy server est ajouté.

## Analyse CVE
L'application s'appui, par défaut, sur une base de données "nvd". Cette base de données permet d'analyser les CVE sur des composants applicatifs, mais ne permet pas de faire des analyse sur des SBOM qui seraient génerer sur des analyse d'OS.

Pour des analyse d'OS, il est interessant d'utiliser Trivy que l'on devra lancer en mode server.

### Analyzer trivy
Pour configurer l'analyzer trivy il faut:
-  se rendre dans administration > secret et créer un secret trivy (Il sera obligatoire pour créer l'analyzer meme si nous n'avons pas créer de credential au lancement de trivy server)
- Se rendre dans administration > Analyzers > Trivy pour activer trivy. En Adresse, il faut saisir http://trivy:10000 (nous utilisons le réseau interne du docker compose)

## Importation de SBOM
### Import via curl
Si le SBOM a été créé sur un serveur distant, il peut etre interessant d'automatiser l'envoi dans sur DT via une commande curl.

Avant, il faudra créer un ApiKey dans Administration > Access Management > Teams
- Créer une team
- Créér une apiKey (permissions: BOM_UPLOAD et PROJECT_CREATION_UPLOAD )


```
curl -X POST \
  http://<dependency_track_ADRESS>/api/v1/bom \
  -H "X-Api-Key: <API_KEY>" \
  -F "projectName=<PROJECT_NAME>" \
  -F "projectVersion=<Project_VERSION>" \
  -F "autoCreate=true" \
  -F "bom=@result.json"
```
