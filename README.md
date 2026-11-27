# SupplierManagement

Application web de gestion des fournisseurs, de leurs informations et des contrats associés. Elle comprend un espace d'administration et un portail destiné aux fournisseurs.

## Fonctionnalités

- Authentification et accès séparés selon le rôle (administrateur ou fournisseur).
- Consultation et gestion des fournisseurs, de leurs catégories et qualifications.
- Portail fournisseur pour renseigner les informations générales, financières et légales, les contacts, les références clients et les remarques.
- Téléversement de documents justificatifs (PDF, JPG et JPEG).
- Création de contrats au format PDF et envoi de notifications par e-mail.
- Mise à jour planifiée des statuts des campagnes et des contrats.

## Technologies

- PHP 8.2 ou supérieur et Laravel 11.
- React 18, Inertia.js et Vite.
- SQLite par défaut (configurable avec une autre base prise en charge par Laravel).

## Prérequis

- PHP 8.2+, Composer et Node.js avec npm.
- Les extensions PHP requises par Laravel et SQLite si vous conservez la base de données par défaut.

## Installation locale

À la racine du dépôt, exécutez :

```bash
composer install
npm ci
cp .env.example .env
touch database/database.sqlite
```

Configurez ensuite `.env` : vérifiez notamment `APP_URL`, `DB_CONNECTION=sqlite` et le chemin `DB_DATABASE` (par défaut, configurez-le sur le chemin absolu de `database/database.sqlite`). Pour utiliser MySQL ou un autre moteur, adaptez les paramètres `DB_*` conformément à la configuration Laravel.

Initialisez l'application et la base :

```bash
php artisan key:generate
php artisan migrate
```

Pour créer le compte administrateur local prévu par le seeder, vérifiez et remplacez d'abord l'adresse e-mail et le mot de passe définis dans `database/factories/UserFactory.php`, puis exécutez :

```bash
php artisan db:seed
```

Ne réutilisez pas les valeurs de développement ni le seeder tel quel en production. Configurez également un service de messagerie dans `.env` : avec la valeur d'exemple `MAIL_MAILER=log`, les e-mails sont écrits dans les journaux au lieu d'être envoyés.

## Lancement en développement

Dans deux terminaux, depuis la racine du projet :

```bash
php artisan serve
```

```bash
npm run dev
```

L'application est alors disponible à l'adresse indiquée par `php artisan serve` (par défaut `http://127.0.0.1:8000`).

Pour générer les ressources front-end de production :

```bash
npm run build
```

## Tests

```bash
php artisan test
```

## Tâches planifiées

Les commandes planifiées sont définies dans `routes/console.php`. Pour les exécuter en continu en environnement local :

```bash
php artisan schedule:work
```

En production, configurez le planificateur Laravel selon la [documentation officielle](https://laravel.com/docs/11.x/scheduling).
