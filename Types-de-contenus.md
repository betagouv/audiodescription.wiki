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

# Film

* Créer un type de contenu “Film” avec le nom machine `movie`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Titre | title | _(par défaut)_ | 1 | Oui |
| A une audiodescription | field_has_ad | Booléen | 1 | Non |
| Genres | field_genres | Référence à une taxonomie : Genre | illimité | Non |
| Réalisateurs | field_directors | Référence à une taxonomie : Réalisateur | illimité | Non |
| Acteurs | field_actors | Référence à une taxonomie : Acteur | illimité | Non |
| Public | field_public | Référence à une taxonomie : Public | 1 | Non |
| Synopsis | field_synopsis | Texte formatté long | 1 | Non |
| Durée du film | field_duration | Number | 1 | Non |
| Nationalité | field_nationality | Référence à une taxonomie : Nationalité | 1 | Non |

* L’URL d’un film doit respecter automatiquement le pattern : `/oeuvres/films/[titre]`
* Les utilisateurs “Contributeur” ou “Super contributeur” peuvent ajouter et modifier des films.
* Seuls les “Super contributeurs” peuvent supprimer les films de tous les utilisateurs.
* Les "Contributeurs" peuvent modifier uniquement leurs films.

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