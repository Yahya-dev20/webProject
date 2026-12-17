# E-Service — Gestion des enseignements

Application web de gestion des enseignements d’un établissement universitaire. Elle centralise les unités d’enseignement (UE), les demandes et affectations des enseignants, les vacataires et plusieurs opérations pédagogiques dans des espaces adaptés à chaque rôle.

> Projet réalisé dans un contexte académique. Les fonctions décrites ci-dessous sont celles visibles dans le code du dépôt.

## Présentation rapide

E-Service propose une interface par rôle pour suivre le cycle de gestion des enseignements : administration des comptes, organisation des UE par filière et département, traitement des demandes de choix, affectation aux enseignants et vacataires, suivi des historiques et échange de notifications. Des outils d’import et d’export facilitent le traitement de données pédagogiques.

## Fonctionnalités

### Espaces et rôles

- **Administrateur** : consulter et gérer les utilisateurs, créer et modifier des comptes, attribuer des rôles et gérer les comptes en attente.
- **Enseignant** : consulter les UE, soumettre une demande ou un choix, suivre ses affectations et son historique, consulter les notifications et importer des notes.
- **Chef de département** : consulter les enseignants et les UE, examiner les choix et demandes, affecter des UE aux professeurs, filtrer des rapports et suivre les affectations.
- **Coordinateur de filière** : gérer le catalogue des UE et les vacataires, affecter des modules, préparer des groupes TD/TP et des emplois du temps, consulter les affectations et importer des descriptifs.
- **Vacataire** : consulter ses UE, ses notifications et importer des notes.

### Outils transverses

- Connexion avec redirection vers l’espace correspondant au rôle.
- Mots de passe stockés sous forme de hachage et changement obligatoire possible à la première connexion.
- Création de comptes avec génération d’un mot de passe temporaire et envoi par courriel via la fonction PHP `mail()`.
- Notifications internes avec état lu/non lu.
- Import de données depuis Excel et export de tableaux vers Excel et PDF.
- Gestion de données liées aux départements, filières, UE, volumes horaires, affectations et historiques.

## Technologies

- **Serveur** : PHP (application procédurale, PDO)
- **Données** : MySQL ou MariaDB
- **Tableurs** : [PhpSpreadsheet](https://github.com/PHPOffice/PhpSpreadsheet)
- **PDF** : [Dompdf](https://github.com/dompdf/dompdf)
- **Interface** : HTML, CSS, JavaScript et thème Bootstrap SB Admin 2 fourni dans le dépôt

## Installation locale

### Prérequis

- PHP 8.1 ou version compatible avec les dépendances Composer du projet, avec PDO MySQL et les extensions requises par PhpSpreadsheet.
- MySQL ou MariaDB.
- Composer.
- Un serveur web local (Apache/XAMPP, par exemple).

### Étapes

1. Placer le dépôt dans le répertoire web local sous le nom `webProject` (plusieurs liens internes utilisent le préfixe `/webProject`).
2. Créer une base de données nommée `EserviceDB` et importer [`Database/eservicedb.sql`](Database/eservicedb.sql) avec phpMyAdmin ou le client MySQL.
3. Vérifier les paramètres de connexion dans [`Model/database.php`](Model/database.php). La configuration actuelle attend MySQL sur `localhost:3306`, l’utilisateur `root` et un mot de passe vide.
4. Installer les dépendances PHP depuis la racine du dépôt :

   ```bash
   composer install
   ```

5. Démarrer Apache et MySQL, puis ouvrir `http://localhost/webProject/`.

L’envoi de courriels de création de compte dépend de la configuration locale de PHP `mail()`. Il peut nécessiter un serveur SMTP ou une configuration de courrier adaptée à l’environnement.

## Organisation du dépôt

```text
Controller/       Logique applicative et actions
Database/         Export SQL de la base de données
Model/            Accès aux données avec PDO
Views/            Écrans, répartis par rôle et opérations
include/          Fonctions communes et import Excel
resources/        Ressources visuelles
vendor/           Dépendances Composer présentes dans le dépôt
```

## Présentation pour un entretien RH

### Pitch de 30 secondes

> « J’ai participé à la réalisation d’E-Service, une application web destinée à simplifier la gestion des enseignements dans un établissement universitaire. La plateforme organise les UE, les demandes et les affectations des professeurs et des vacataires. J’ai travaillé sur une application PHP connectée à MySQL, avec des espaces distincts selon les responsabilités, ainsi que des imports et exports de données. Ce projet m’a permis de relier des besoins métier concrets à la conception d’une application web complète. »

Adaptez « participé » et la phrase sur votre contribution à ce que vous avez personnellement réalisé.

### Points à expliquer

- **Le besoin** : centraliser des opérations auparavant dispersées autour des UE, des affectations et des demandes pédagogiques.
- **Les utilisateurs** : cinq rôles avec des parcours différents, de l’administration à l’enseignement et à la coordination de filière.
- **La conception** : séparation des vues par rôle, logique de traitement dans les contrôleurs et accès aux données via PDO et des requêtes préparées.
- **La valeur métier** : rendre les demandes et affectations visibles, conserver un historique et faciliter les échanges par notifications.
- **Les imports/exports** : réduire la ressaisie des données et produire des fichiers exploitables avec PhpSpreadsheet et Dompdf.
- **Les apprentissages** : modélisation relationnelle, authentification, autorisations par rôle, intégration de bibliothèques PHP et traduction de règles métier en fonctionnalités.

### Questions possibles en entretien

1. Quel problème concret l’application cherche-t-elle à résoudre ?
2. Comment les espaces et les autorisations varient-ils selon le rôle ?
3. Comment les demandes d’UE deviennent-elles des affectations ?
4. Quelle partie avez-vous personnellement conçue ou développée ?
5. Quelle difficulté technique avez-vous rencontrée et comment l’avez-vous résolue ?
6. Si vous poursuiviez le projet, que prioriseriez-vous ?

Pour la dernière question, vous pouvez évoquer une configuration centralisée par variables d’environnement, des tests automatisés, un contrôle d’accès renforcé, une validation plus poussée des imports et une configuration d’envoi de courriels adaptée au déploiement.

## Pistes d’évolution

- Ajouter une configuration d’environnement distincte pour le développement et la production.
- Renforcer les contrôles d’accès aux actions et la validation des fichiers importés.
- Ajouter une couverture de tests automatisés pour les règles de gestion principales.
- Documenter le schéma de données et préparer un jeu de démonstration sans données personnelles.
- Configurer un service d’envoi de courriels fiable pour les comptes créés.

## Auteur et dépôt

- Dépôt : [Yahya-dev20/webProject](https://github.com/Yahya-dev20/webProject)
- Licence : aucune licence n’est déclarée dans le dépôt à ce jour.
