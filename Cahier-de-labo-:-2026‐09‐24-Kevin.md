J'ai réalisé au cours de cette séance la base du projet Django pour notre site web, en incluant également HTMX pour prévoir les rafraichissements partiels de page. L'utilisation de Django fait que notre projet suit principalement une architecture MVT (variante du MVC) : Model - View - Template. 

Nous allons utiliser Django Channels pour gérer le multijoueur à l'aide de WebSockets. Cela a provoqué plusieurs débats concernant notre modèle de données, n'étant pas encore sûrs de ce qui serait préférable de garder "en dur" dans la base de données ou de manière plus temporaire dans les WebSockets, s'agissant ici de courtes parties multijoueur où des informations vont régulièrement changer.

Voici le modèle de données MCD simple proposé pour l'instant à traduire dans Django, qui sera susceptible d'évoluer : 

<img width="860" height="351" alt="image" src="https://github.com/user-attachments/assets/7b4f8ae6-af2d-4816-b6f7-be7ed4bb8bbb" />

A noter que Django inclue déjà partiellement le modèle User pour les champs username, password et email. Il faudra donc compléter ce modèle ou créer une seconde table avec un enregistrement de score lié à chaque User respectif.

Nous avons commencé à travailler sur un petit exemple de projet WebSockets avec Django Channels afin de prendre en main les fonctionnalités basiques avant de se jeter dans la programmation du système multijoueur.

(Oubli de remplissage du cahier de labo le jour même, complété donc ce jour le 26/09)