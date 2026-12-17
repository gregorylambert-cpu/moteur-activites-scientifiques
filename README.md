# Moteur de recherche des ressources de médiation INRAE

Déploiement GitHub Pages : placer `index.html` à la racine du dépôt.

Cette version intègre le référentiel des 18 centres INRAE et l’affichage progressif des résultats par lots de 10. Les dix premiers résultats conservent la diversification des formats ; les suivants reprennent le classement global par pertinence.

Corpus : 530 ressources actives (672 notices d’origine − 11 exclusions initiales − 23 portails écartés − 38 doublons − 5 projets de recherche − 4 articles doublonnant une ressource − 61 liens cassés). Le détail est dans le classeur `corpus_INRAE_final.xlsx`.

Filtre « Type de contenu » : 10 types ordonnés par intérêt pour un médiateur, avec effectifs selon la recherche en cours ; les filtres Domaine et Centre proposent aussi une option « Non renseigné ». Recherche : un terme doit correspondre à un début de mot. Un formulaire de retour (bandeau bêta, pied de page, bouton « Signaler » sur chaque fiche) envoie les messages par e-mail : voir le bloc FEEDBACK au début du script de index.html (clé Web3Forms ou adresse e-mail à renseigner).
