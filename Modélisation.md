# Gérer le menu des pizzas
## Type de routes :
### Pizzas
* **Ajouter** une pizza (**POST** /pizzas)
* **Modifier** une pizza (**PUT** /pizzas)
* **Supprimer** une pizza (**DELETE** /pizzas/:id)
* **Lister** les pizzas (**GET** /pizzas)
* **Avoir** les détails d'une pizza (**GET** /pizzas/:id)

### Ingrédients
* **GET** /ingrédients
* **POST** /ingrédients
* **DELETE** /ingrédients/:id

## Modélisation de la base de données
### Les 3 entités :

* **Pizzas** : Représente toutes les pizzas proposées.
* **Ingrédients** : Liste tous les ingrédients qui sont disponibles.
* **Pizzas Ingrédients** : Il fait le lien entre les pizzas et leurs ingrédient.