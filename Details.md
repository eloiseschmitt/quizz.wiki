# #Quizz culture G

## Idées

* Faire un menu déroulant sur le thème des questions

* Proposer theme = all (-> faire un appel sans spécifier de catégorie)

* Proposer niveau de difficulté (1, 2, 3)

* Afficher à chaque fois la réf wikipédia

* Si réponse correct (=0), afficher bravo !

* Si réponse fausse (=1), afficher perdu !

* Pour les 2 afficher la réponse, le lien wiki + bouton "question suivante"

* tests unitaires => pas encore dispo en vue3

  ### V2:

  * "commencer une partie" bouton
  * afficher un compteur de points
  * Configurer une Ci avec tests linter, tests u et tests fonctionnels



## Composants:

* header
* Select options (catégories + difficulté)
* affichage question
* form réponse + bouton valider
* affichage réponse + lien
* bouton suivant
* timer (1 appel / minute)



## Notes: 

* Api doc: https://www.kiwime.com/oqdb/pdf/openquizzdb_api.pdf 
* clé Api: CW369ZE3QZ
* Détail ultra relou, l'api n'accepte qu'un appel / minute !
* Compliqué les tests unitaires pour vuejs3
* https://www.vuemastery.com/courses/vue-3-essentials/lifecycle-hooks/ 



Suite:
* Ajouter bouton "question suivante".
* gérer l'ui tout claqué au sol là
* Ajouter un minuteur pour rendre cliquable les options et le bouton suivant que toutes les minutes
* Afficher le select de réponse après les avoir "mélangé"
* Arrivé à zéro remettre le compteur à zero
