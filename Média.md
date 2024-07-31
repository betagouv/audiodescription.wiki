# Document
* Créer un type de média “Document” avec le nom machine `document`.
* Ajouter les champs nécessaires

Champ | Nom machine | Type | Nombre | Obligatoire
-- | -- | -- | -- | --
Nom | name | (par défaut) | 1 | Oui
Fichier | field_media_file | Fichier | 1 | Oui
Langue du document | field_media_language | Liste déroulante | 1 | Oui

* Les utilisateurs “Contributeur” ou “Super contributeur” peuvent ajouter, modifier des documents.
* Seuls les “Super contributeurs” peuvent supprimer tous les documents.
* Les “Contributeurs” peuvent uniquement supprimer leurs documents.

# Image
* Créer un type de média “Image” avec le nom machine `image`.
* Ajouter les champs nécessaires

Champ | Nom machine | Type | Nombre | Obligatoire
-- | -- | -- | -- | --
Nom | name | (par défaut) | 1 | Oui
Fichier | field_media_image | Image | 1 | Oui


* Les utilisateurs “Contributeur” ou “Super contributeur” peuvent ajouter, modifier des images.
* Seuls les “Super contributeurs” peuvent supprimer toutes les images.
* Les “Contributeurs” peuvent supprimer uniquement leurs images.