# Moteur de recherche des ressources de médiation INRAE

Déploiement GitHub Pages : placer `index.html` à la racine du dépôt.

Cette version intègre le référentiel des 18 centres INRAE et l’affichage progressif des résultats par lots de 10. Les dix premiers résultats conservent la diversification des formats ; les suivants reprennent le classement global par pertinence.

Corpus : 527 ressources actives (672 notices d’origine − 11 exclusions initiales − 23 portails écartés − 38 doublons − 5 projets de recherche − 4 articles doublonnant une ressource − 64 liens cassés). Le détail est dans le classeur `corpus_INRAE_final.xlsx`.

Filtre « Type de contenu » : 10 types ordonnés par intérêt pour un médiateur, avec effectifs selon la recherche en cours ; les filtres Domaine et Centre proposent aussi une option « Non renseigné ». Recherche : un terme doit correspondre à un début de mot. Les retours se font par e-mail : bandeau bêta, lien en pied de page et bouton « Signaler un problème » sur chaque fiche ouvrent un message pré-rempli (version, recherche en cours, fiche concernée). Ils arrivent à gregory.lambert@inrae.fr (constante CONTACT_EMAIL, au début du script de index.html).
