## Identification du problème
Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  

## Collecte des symptômes
Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 

* Nommez-le
* Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
* Donnez un screenshot de l'output obtenu 
* Indiquez ce que vous déduisez de cet output
Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 

## Description du problème 
* Où se trouve l'erreur?   
* Quel est le lien entre les symptômes et cette erreur? 

## Proposition de solution 
* Que faire pour régler le problème? 
* Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 

# Situation 1 
## Identification du problème
Dans un premier temps, on va démarrer les machines et les services et vérifier qu'ils tournent avec netstat -nltpu ou ps -A 
Pas de soucis jusqu'à maintenant 

* On va vérifier que le dhcp fonctionne en vérifiant la configuration ip sur un poste client  ✔

![image](https://github.com/user-attachments/assets/049b1b5d-7cf2-450a-9d5a-2e354a78a0db)

* On va vérifier la connectivité internet en faisant un ping vers l'extérieur  ✔

![image](https://github.com/user-attachments/assets/88566b84-a39d-4944-99b5-5165051bcbaa)

* On va vérifier la résolution DNS externe avec un ping vers www.google.com ❌


## Collecte des symptômes
## Description du problème 
## Proposition de solution 

# Situation 2 
## Identification du problème
## Collecte des symptômes
## Description du problème 
## Proposition de solution 

# Situation 3 
## Identification du problème
## Collecte des symptômes
## Description du problème 
## Proposition de solution 
