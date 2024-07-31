# Acteur

* Créer une taxonomie “Acteur” avec le nom machine `actor`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Nom | name | _(par défaut)_ | 1 | Oui |
| Prénom | field_taxo_firstname | Texte court | 1 | Oui |


* Les utilisateurs “Contributeur” ou “Super contributeur” peuvent ajouter et modifier des acteurs.
* Seuls les utilisateurs “Super contributeur” peuvent supprimer des acteurs.

# Collection

* Créer une taxonomie “Collection” avec le nom machine `collection`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Nom | name | _(par défaut)_ | 1 | Oui |
| Description | description | _(par défaut)_ | 1 | Non |
| Films | field_taxo_movies | Référence à une entité : Films | illimité | Oui |


* Les utilisateurs “Contributeur” ou “Super contributeur” peuvent ajouter, modifier et supprimer des collections.


# Genre

* Créer une taxonomie “Genre” avec le nom machine `genre`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Nom | name | _(par défaut)_ | 1 | Oui |

* Seuls les utilisateurs “Super contributeur” peuvent ajouter, modifier et supprimer des genres.

# Nationalité

* Créer une taxonomie “Nationalité” avec le nom machine `nationality`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Nom | name | _(par défaut)_ | 1 | Oui |

* Seuls les utilisateurs “Super contributeur” peuvent ajouter, modifier et supprimer des nationalités.

# Public
Cette taxonomie est utilisée pour catégoriser les films selon le public associé.

* Créer une taxonomie “Public” avec le nom machine `public`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Nom | name | _(par défaut)_ | 1 | Oui |
| Code | field_taxo_code | Texte court | 1 | Oui |

* Seuls les utilisateurs “Super contributeur” peuvent ajouter, modifier et supprimer des publics.

# Réalisateur

* Créer une taxonomie “Réalisateur” avec le nom machine `director`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Nom | name | _(par défaut)_ | 1 | Oui |
| Prénom | field_taxo_firstname | Texte court | 1 | Oui |


* Les utilisateurs “Contributeur” ou “Super contributeur” peuvent ajouter et modifier des réalisateurs.
* Seuls les utilisateurs “Super contributeur” peuvent supprimer des réalisateurs.