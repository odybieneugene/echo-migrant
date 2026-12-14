# Echo Migrant — journal en ligne sur les migrations

Version d'origine (PHP / Laravel) du journal numérique **Echo Migrant**. Le projet a ensuite été reconstruit en Java pour le titre CDA : voir [echo-migrant-CDA](https://github.com/odybieneugene/echo-migrant-CDA).

## Fonctionnalités

- Authentification API avec **Laravel Sanctum**
- **Rôles** : administrateur, journaliste, rédacteur, lecteur (middleware `CheckRole`)
- Gestion des articles : brouillon / publié, article en vedette
- Champs SEO et métadonnées par article
- Tableau de bord avec statistiques et filtres par statut
- Pagination, index de base de données et chargement différé des images

## Stack

- **PHP / Laravel**, vues **Blade**
- **JavaScript** et CSS côté client
- **Docker** (dossier `docker/`) pour l'environnement
- Documentation dans `docs/`

## Lancer le projet

```bash
cd src
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

## Auteur

Ody Bien-Eugène — [profil GitHub](https://github.com/odybieneugene)
