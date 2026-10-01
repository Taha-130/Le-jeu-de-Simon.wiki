Poursuite de l'implémentation des bases du site web avec Django : 

Un système d'authentification a finalement été prévu pour gérer plus facilement quels utilisateurs sont en jeu et aussi permettre un leaderboard.

J'ai commencé à réaliser ce système d'authentification à l'aide du modèle User intégré à Django et de la classe ModelForms, qui permet de générer automatiquement des blocs de formulaires HTML à partir des types de données des attributs renseignés dans les modèles Django.

Cela prend un peu plus de temps à prendre en main pour la première fois, mais j'espère que cela nous fera gagner du temps pour la suite plutôt que d'avoir à élaborer manuellement des formulaires HTML qui ne sont que des "miroirs" des données attendues par le modèle dans la plupart des cas. 

Le cahier des charges sera donc à prochainement modifier en conséquence pour refléter ce changement (authentification finalement intégrée au projet), et aussi pour fixer les technologies choisies qui sont en train de se préciser progressivement : 
- backend géré par Django, avec Django Channels en complément pour l'échange d'informations des joueurs en partie grâce aux WebSockets
- frontend HTML, CSS et Javascript (avec Bootstrap et probablement HTMX qui nous seront également utiles pour l'interface)
- logique de serveur autoritaire prévue : le navigateur transmet les actions des joueurs, mais c'est le serveur qui décide si elles sont valides et qui maintient l'état officiel de la partie