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

![image](https://github.com/user-attachments/assets/74d9ac4b-8018-4178-91b0-f1c902e4f3fc)

## Collecte des symptômes
Afin de récupérer plus d'informations sur ce qui se passe je vais : 
1. Démarrer une capture wireshark sur le lien entre un poste client et le switch du réseau interne 
2. Effectuer depuis le poste client un nslookup www.google.com 192.168.0.2 pour interroger le résolveur et générer du traffic DNS que je vais récupérer sur wireshark  
 
* interrogation du résolveur 

![image](https://github.com/user-attachments/assets/db269789-ce43-400f-a76e-6ec94043266f)

* trace Wireshark correspondante 

![image](https://github.com/user-attachments/assets/5d1784f2-0632-49bd-a770-b47d82844a3a)

En observant ces deux Screenshots, on voit que le client arrive à contacter le résolveur, il reçoit aussi une réponse, ça veut dire que le service écoute sur le bon port, mais on voit que la réponse indique un statut REFUSED 
 
## Description du problème 
![image](https://github.com/user-attachments/assets/8beb367d-da73-48fd-a32f-0e8053460610)

En observant de plus près la réponse du résolveur, on remarque dans les flags, que le client fait une requête récursive mais que le résolveur ne les accepte pas, il ne peut pas en faire
On a donc une idée plus précise de ou se trouve le problème de ce résolveur, je vais aller jeter un œil dans le fichier de configuration du résolveur (etc/bind/named.conf) 

* Problème identifié ✔

![image](https://github.com/user-attachments/assets/48734518-6088-4915-8ff8-067abf7668a4)

Voilà, l'adresse réseau qui est autorisée à faire des requêtes récursives n'est pas bonne (192.168.1.0/24), elle n'inclut pas les postes client du réseau interne (192.168.0.0/24)

## Proposition de solution 

Pour résoudre ce problème il suffit de corriger cette addresse et de relancer le service

On peut essayer de refaire un ping vers www.google.com et si ça fonctionne, on peut en déduire qu'on a réglé le soucis

* Problème réglé ✔

![image](https://github.com/user-attachments/assets/1ad51bee-bd69-4d7c-8d65-043456d2fa85)


# Situation 2 
## Identification du problème
Dans un premier temps, on va démarrer les machines et les services et vérifier qu'ils tournent avec netstat -nltpu ou ps -A 
Pas de soucis jusqu'à maintenant 

* On va vérifier que le dhcp fonctionne en vérifiant la configuration ip sur un poste client  ✔

![image](https://github.com/user-attachments/assets/e80ac2c3-c90a-4f73-b38e-6901102b036a)

* On va vérifier la connectivité internet en faisant un ping vers l'extérieur  ✔

![image](https://github.com/user-attachments/assets/e93fea30-ecb4-4ff1-a85f-ba93b204f6f7)

* On va vérifier la résolution DNS externe avec un ping vers www.google.com ✔

![image](https://github.com/user-attachments/assets/c95088fb-6b5e-4041-abf3-77bd4b8a7e88)

* On va vérifier la résolution interne avec un ping vers une machine interne ❌

![image](https://github.com/user-attachments/assets/b3162cb5-1b82-492a-b2eb-99122e967f9b)

## Collecte des symptômes
## Description du problème 
## Proposition de solution 

# Situation 3 
## Identification du problème
## Collecte des symptômes
## Description du problème 
## Proposition de solution 
