# Article

* Créer un type de contenu “Article” avec le nom machine `article`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Titre | title | _(par défaut)_ | 1 | Oui |
| Contenu | field_content | Paragraph | illimité | Oui |


* L’URL d’un film doit respecter automatiquement le pattern : `/article/[titre]`
* Les utilisateurs “Contributeur” ou “Super contributeur” peuvent ajouter et modifier des articles.
* Seuls les “Super contributeurs” peuvent supprimer les articles de tous les utilisateurs.
* Les "Contributeurs" peuvent modifier uniquement leurs articles.

# Page

* Créer un type de contenu “Page” avec le nom machine `page`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Titre | title | _(par défaut)_ | 1 | Oui |
| Contenu | field_content | Paragraph | illimité | Oui |


* L’URL d’un film doit respecter automatiquement le pattern : `/[titre]`
* Les utilisateurs “Contributeur” ou “Super contributeur” peuvent ajouter et modifier des pages.
* Seuls les “Super contributeurs” peuvent supprimer les pages de tous les utilisateurs.
* Les "Contributeurs" peuvent modifier uniquement leurs pages.