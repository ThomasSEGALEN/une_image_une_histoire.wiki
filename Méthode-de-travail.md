## Créer ma branche  
  
Se positionner sur la branche `develop` :  
```
git checkout develop
```  
Récupérer les modifications distantes. Il est possible que quelqu'un ait fusionné son travail sur la branche principale.  
```
git pull origin develop
```  
Créer la branche de ma tâche depuis la branche `develop` :  
```
git checkout -b branch_name
```  
  
## Le nom de mon commit  
  
La norme est la suivante :
```
type/description
```  
Où le type peut être :  
- **feat** : Pour une tâche qui concerne une fonctionnalité  
- **fix** : Pour un tâche qui concerne un bug/issue  
La description, écrite en "[kebab-case](https://fr.wiktionary.org/wiki/kebab_case)", explique l'objectif du commit.  
**Exemple :**  
```
feat/add-authentification-page
```  
  
## Pull request  
  
Pour intégrer votre travail au projet, vous allez maintenant devoir créer une *pull request*. Dans un premier temps, il est nécessaire d'envoyer votre branche sur le serveur distant. Pour se faire, tapez la commande suivante (en pensant à l'adapter) :  
```
git push origin branch_name
```
Ensuite, sur GitHub dans l'onglet `Pull requests` vous pourrez créer votre PR en sélectionnant votre branche.  
![pull-request](https://user-images.githubusercontent.com/73218293/199505362-299c7dab-e5a7-4cb4-b728-4a639fe4aa92.PNG)  
Pensez ensuite à saisir la personne en charge de la revue de code (c'est cette personne qui acceptera la PR).  
![pull-request-2](https://user-images.githubusercontent.com/73218293/199506726-8769145e-e850-4e34-88f0-ec63ea419620.PNG)  
**Note :** Pour empêcher l'intégration de votre travail à la branche principale `master`, vous pouvez ajouter `WIP:` au début du nom de votre PR. Un cas d'utilisation pourrait être si vous n'avez pas fini votre travail.  