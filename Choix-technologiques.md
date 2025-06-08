# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

**FastAPI**

## 1.1 Justification du choix 

Nous avons choisi FastAPI pour gérer la couche backend de notre application, notamment l’interface avec la base de données. Ce choix n’est pas dû uniquement à une familiarité préalable, mais repose sur plusieurs avantages techniques comparatifs.

FastAPI se démarque par :

    Sa rapidité d’exécution, comparable à Node.js ou Go, grâce à son utilisation d’ASGI et de la bibliothèque Starlette (Ressource #3).

    Sa déclaration explicite des schémas de données via Pydantic, ce qui permet une validation automatique des entrées/sorties et réduit les erreurs lors des échanges avec la base.

    Une documentation automatique intégrée via Swagger/OpenAPI, ce qui facilite énormément les tests et le travail collaboratif.

    Une prise en charge native des opérations asynchrones, très utile pour optimiser les performances lors des appels à la base de données.

## Comparaison avec d'autres frameworks

Django REST Framework : très complet et robuste, mais plus lourd à configurer pour des projets légers. Il impose aussi une structure plus rigide, ce qui limite la flexibilité rapide dans les phases de prototypage.

Flask : plus simple mais moins structuré. Il nécessite de nombreuses extensions pour égaler les fonctionnalités que FastAPI propose nativement (authentification, documentation, validation, etc.).

Express.js (Node.js) : très populaire et performant, mais implique un changement de langage (JavaScript côté serveur), ce qui aurait compliqué l’uniformité du code base.

##Références

[FastAPI Benchmarks](https://fastapi.tiangolo.com/benchmarks/) – Documentation officielle — Ressource #3

[RealPython: "Why FastAPI is the fastest growing Python web framework"](https://realpython.com/fastapi-python-web-apis/) — Ressource #5

[Comparaison Django/Flask/FastAPI](https://towardsdatascience.com/django-vs-flask-vs-fastapi-a-comparative-guide-2023-48cc8f7f4a8b) — Ressource #6

# 2. Backend : base de données

**[Technologies choisies avec justification]**

## 2.1 Justification du choix 

# 3. Frontend

**[Technologies choisies avec justification]**

## 3.1 Justification du choix 


# 4. Autres choix

