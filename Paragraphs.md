# Appel à l'action

* Créer un type de paragraph “Appel à l'action” avec le nom machine `pg_cta`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Lien | field_pg_link| Lien | 1 | Non |
| Est externe ? | field_pg_is_external |Booléen | 1 | Non |

**Attention**, ce type de paragraph ne peut pas être contribué directement dans un contenu. 

# Documents à télécharger

* Créer un type de paragraph “Documents à télécharger” avec le nom machine `pg_documents`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Titre du paragraphe | field_pg_title | Texte court | 1 | Oui |
| Documents | field_pg_documents | Média Document | illimité | Non |


# Paragraphe

* Créer un type de paragraph “Paragraphe” avec le nom machine `pg_paragraph`.
* Ajouter les champs nécessaires

| **Champ** | **Nom machine** | **Type** | **Nombre** | **Obligatoire** |
|---|---|---|---|---|
| Titre du paragraphe | field_pg_title | Texte court | 1 | Oui |
| Texte | field_pg_text | Texte long formatté | 1 | Non |
| Image | field_pg_image | Média Image | 1 | Non |
| Appel à l'action | field_pg_cta | Paragraphe | 1 | Non |

