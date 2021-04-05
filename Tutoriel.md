# Synchro Calculator - Tuto

## Interface générale
![Interface](https://github.com/alrapal/SynchroCalculator/blob/master/TutorialResources/interface.png)
## Adversaire
### Résistances:
![Adversaire](https://github.com/alrapal/SynchroCalculator/blob/master/TutorialResources/Capture%20d%E2%80%99e%CC%81cran%202021-03-24%20a%CC%80%2011.36.01.png)
1. Entrez ici les résistances air fixes de l'adversaire (pensez à ajouter les éventuels réductions fixes comme rempart des Fécas par exemple).
***
En attendant une mise à jour sur les boosts alliés sur la synchro. Vous pouvez ajouter des dommages fixes en ajustant les résistances. Par exemple, en faisant une maitrise de l'arc sur la synchro, enlever 60 de résistances fixes. 
***

2. Entrez les résistances air en %
### Dommages subits:
![dommages subits](https://github.com/alrapal/SynchroCalculator/blob/master/TutorialResources/dommages%20subits.png)

Cette partie est dédiée aux dommages subits (Bouclier Féca, souffrance du Sacrieur, vulnérabilité du Pandawa par exemple. 
#### Pour ajouter un bonus:
1. Donnez un intitulé au choix au bonus dans la partie "nom" (facultatif)
2. Ecrivez la valeur comme indiquée dans la timeline en regardant les effets sur l'adversaire (exemple: dommages subits x70%). N'entrez que la valeur sans le "%"
3. Appuyez sur le bouton "+"
4. Activez ou désactivez la prise en compte du multiplicateur dans le calcul de dommages en activant ou désactivant la checkbox en face du multiplicateur choisi.

#### Pour enlever un bonus de la liste:
1. Sélectionnez le en cliquant sur le bonus dans la liste
2. Cliquez sur le bouton "-"

### Boucliers et items légendaires:
![shieldsandepics](https://github.com/alrapal/SynchroCalculator/blob/master/TutorialResources/Capture%20d%E2%80%99e%CC%81cran%202021-03-24%20a%CC%80%2011.36.56.png)

> Pour l'instant, les sorts modifiants les résistances mêlées ou distances ne sont pas pris en charge par le calculateur. 

Vous pouvez ajouter ici le bouclier de votre adversaire ainsi que les éventuels items légendaires portés.
#### Pour ajouter un item: 
1. Ecrivez le nom ou une partie du nom de l'item que vous voulez ajouter
2. Si l'item est disponible dans la liste de suggestion, sélectionnez le.
3. Cliquez sur le bouton "+"

Si votre item n'est pas présent, c'est qu'il n'influence pas les dommages de la Synchro.

#### Pour enlever un item:
1. Sélectionnez le en cliquant sur le bonus dans la liste
2. Cliquez sur le bouton "-"

## Synchro
![Synchro](https://github.com/alrapal/SynchroCalculator/blob/master/TutorialResources/synchro.png)
1. Entrez votre base de dommage pour votre Synchro
  - Par défaut la base est celle du niveau 200
  - Pour connaitre votre base, il suffit de faire exploser votre synchro directement après l'avoir invoquée sur une cible qui possède 0% air.
  - La dernière base utilisée est sauvegardée d'une utilisation a l'autre par le calculateur.

> Les dommages de base de la Synchro évoluent en fonction du niveau du xélor de manière non linéaire. Cette solution est la seule permettant un calcul de dommages fiable pour les niveaux en dessous du niveau 200 en attendant d'obtenir une formule claire pour les dommages. 

2. Vous pouvez entrer le boost manuellement (pensez à inclure le téléfrag qui déclenchera l'explosion dans le calcul). Vous devez entrer un multiple de 200 sans le signe "%"
3. Si votre Synchro est tuée, vous pouvez en générer une neuve en cliquant sur "Nouvelle Synchro"
## Dommages
![Dommages](https://github.com/alrapal/SynchroCalculator/blob/master/TutorialResources/Capture%20d%E2%80%99e%CC%81cran%202021-03-24%20a%CC%80%2011.37.08.png)

Les dommages en face de la flèche représentent les dommages de la Synchro effectués à distance, ceux en face de l'épée, en mêlée. 
Pour calculer les dommages, cliquez sur "Calculer".

Si vous souhaitez réinitialiser l'appli, cliquez sur "Reset". 

## Messages d'erreur
![erreurs](https://github.com/alrapal/SynchroCalculator/blob/master/TutorialResources/Capture%20d%E2%80%99e%CC%81cran%202021-03-24%20a%CC%80%2011.37.20.png)

En dessous de la partie calcul, se trouve un espace sur lequel vous pouvez lire les différents messages d'erreur si vous effectuez une manoeuvre non autorisée (un objet introuvable, des formats invalides, etc). 

## Interface des sorts
![sorts](https://github.com/alrapal/SynchroCalculator/blob/master/TutorialResources/Capture%20d%E2%80%99e%CC%81cran%202021-03-24%20a%CC%80%2011.37.27.png)

Lorsque vous générez un téléfrag avec un sort qui boost votre synchro, vous pouvez cliquez dessus. Cela produira les effets suivants:
1. Le sort sélectionné se grisera, vous montrant que vous l'avez déjà utilisé pour booster votre Synchro
2. Le boost de la Synchro sera mis a jour en fonction du nombre de sorts sélectionnés. 

#### Important:
- Les variantes sont liées. Vous ne pourrez pas sélectionner un sort et sa variante en même temps
- Les bugs venant du jeu ne sont pas pris en compte. Certains sorts ne boostent pas la Synchro comme ils devraient, ceci n'est pas pris en charge par le Synchro Calculator

## Garder au premier plan
![onTop](https://github.com/alrapal/SynchroCalculator/blob/master/TutorialResources/Capture%20d%E2%80%99e%CC%81cran%202021-03-24%20a%CC%80%2011.37.34.png)

En cochant cette case, l'appli restera au premier plan. Vous pourrez ainsi garder un oeil sur l'évolution de votre Synchro ainsi que sur le combat en cours