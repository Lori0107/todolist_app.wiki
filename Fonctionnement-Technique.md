L'application utilise les langages HTML/CSS/Javascript.

### Organisation des fichiers

Fichier | Rôle |
--- | --- |
App.js | Permet l’initialisation de l’application. |
Store.js | Orchestre l'enregistrement des données de l’application dans le Local Storage de l’utilisateur. |
Model.js | Permet l’administration/modification des données présentes dans le Store. |
Controller.js | Fais le lien entre la View (notamment les actions de l’utilisateur) et le Model (Administration/Modification des données de l’application). |
View.js | Gestionnaire des évènement/actions de l’utilisateur sur son interface navigateur. |
Template.js | Permet une création/mise à jour ‘dynamique’ du contenu de l’interface utilisateur (ce que l’utilisateur voit sur son navigateur). |
Helper.js | Regroupe les fonctions ‘helpers’, facilitant certains aspects de la logique du code (Gestion des évènements sur l’interface utilisateur, récupération d’éléments du DOM,…). |


### Ajout de nouvelles fonctionnalités

  

### Testing

L’application dispose de tests. Il est fortement recommandé de mettre en place des tests à chaque nouvelle fonctionnalité ajoutée à cette application. Ils permettent de s’assurer du bon fonctionnement de la fonctionnalité créée, mais aussi de vérifier que celle-ci ne ‘casse’ pas certains comportements déjà existants sur le l'application.<br>
Les tests (présents dans le dossier ./test) sont réalisés via le framework Jasmine.
