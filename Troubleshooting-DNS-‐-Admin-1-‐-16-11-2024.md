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

![image](https://github.com/user-attachments/assets/77d76157-44c7-4aab-9fb6-208f6a2ed3f7)

## Collecte des symptômes
On sait donc désormais qu'il y a un problème avec la résolution de noms interne 

1. On va vérifier si le résolveur délègue bien les requêtes qui concernent la zone woodytoys.lab vers le soa qui fait autorité sur cette zone 

Pour ce faire je vais : 
* Démarrer une capture Wireshark sur le lien entre le soa et le switch du réseau interne 
* Depuis un poste client, faire une requête de résolution interne 

* requête Dns interne 

![image](https://github.com/user-attachments/assets/8521d7f5-f4c6-41cf-a796-af3584cef712)

* trace Wireshark correspondante 

![image](https://github.com/user-attachments/assets/783b696c-524d-46ca-a5ff-d3249a605886)


On voit ici que l'écran est blanc, ce qui montre que les requêtes ne sont pas délégués depuis le resolveur

Réglons donc ce problème d'abord et voyons si ça règle tout les soucis 

![image](https://github.com/user-attachments/assets/351b55bc-11c3-444a-8a49-d79358bc66d1)

à mon avis ici, il manque l'option "forward only" 
ce que fait, cette option, c'est qu'il va forcer le résolveur à déléguer la requête dns qui concerne la zone woodytoys.lab sans essayer de la résoudre 
je rajoute donc la ligne et je réesaie

* requête Dns interne 

![image](https://github.com/user-attachments/assets/8521d7f5-f4c6-41cf-a796-af3584cef712)

* trace Wireshark correspondante 

![image](https://github.com/user-attachments/assets/fcc42b07-abcc-42c3-9f51-8a9379de2fc8)

Ok, on avance, désormais les requêtes arrivent jusqu'au soa mais il semblerait que le service DNS ne soit pas atteignable 
je vais utiliser netstat -nltpu sur le soa pour essayer d'en apprendre un peu plus

*  netstat -nltpu sur le soa 

![image](https://github.com/user-attachments/assets/0fb30b36-9d50-47a3-9d31-896feab71c73)

le problème ici c'est que le service écoute sur 127.0.0.1 (localhost). Cela signifie que le service DNS est actuellement configuré pour répondre uniquement aux requêtes provenant de la machine locale. 

Pour changer ceci, il faut que j'aille modifier dans le fichier etc/bind/named.conf 

![image](https://github.com/user-attachments/assets/643a7fc9-712c-4175-aeb2-ec9f5f53f390)

à la place de 127.0.0.1 je vais mettre any 
Le serveur DNS écoutera sur toutes les adresses IP associées à toutes les interfaces réseau pour les requêtes IPv4.

Je relance le service 

## Description du problème 
cfr le point ci-dessus
### Résumé : 
* Le résolveur ne déléguaient pas le requête de la zone woodytoys.lab au soa 
* Le soa n'écoutaient pas sur les bonnes addresse ip 

## Proposition de solution 
cfr le point **Collecte des symptômes**
### Résumé  : 
* J'ai modifié dans le résolveur (named.conf), la partie concernant la délégation en rajoutant "forward only"
* Dans le soa, j'ai modifié le fichier named.conf pour changer les ip qui vont être à l'écoute 

Suffit de voir si le soucis est réglé en essayant de refaire un ping vers le réseau interne 

* ping www.woodytoys.lab 

![image](https://github.com/user-attachments/assets/02989e0c-381d-4eeb-9b6b-2304616b89ec)

* nslookup mail.woodytoys.lab

![image](https://github.com/user-attachments/assets/123bbbf4-6490-437d-8d11-bc89c1e4fa4b)

# Situation 3 
## Identification du problème
Dans un premier temps, on va démarrer les machines et les services et vérifier qu'ils tournent avec netstat -nltpu ou ps -A 

Pas de soucis jusqu'à maintenant 

* On va vérifier que le dhcp fonctionne en vérifiant la configuration ip sur un poste client  ✔
* On va vérifier la connectivité internet en faisant un ping vers l'extérieur  ✔
* On va vérifier la résolution DNS externe avec un ping vers www.google.com ✔


(pas de screen, c'est exactement la même chose que les situations précédentes)

* On va vérifier la résolution interne avec un ping vers une machine interne ❌

![image](https://github.com/user-attachments/assets/088dc439-0cb5-4a90-8e7b-5235a3d4a55c)


Il y a donc de nouveau un problème avec la résolution dns interne

## Collecte des symptômes

on va faire comme précédemment et vérifier que le résolveur délègue bien les requêtes vers le soa 



* tentative de résolution DNS interne 

![image](https://github.com/user-attachments/assets/f928c359-1b25-40de-a9ff-af85329ca68f)

* capture Wireshark correspondante entre le switch et le soa 

![image](https://github.com/user-attachments/assets/7287dbb4-0d85-4d18-b499-ddd75ec4fb68)

On voit de nouveau que le résolveur ne fait pas correctement son travail, et que le soa ne voit pas la requête qui est censée lui être adressée 


## Description du problème 

cette fois ci, dans le résolveur il manque carrément toute la partie qui concerne la délégation de zone : 

![image](https://github.com/user-attachments/assets/ebaa10a1-9a2c-406f-91a9-8260a943670f)


c'est un problème puisqu'il va traiter toutes les requêtes de la même manière, alors que je veux qu'il envoie les requêtes qui concernent la zone woodytoys.lab vers le serveur soa qui est autoritaire dans cette zone.

## Proposition de solution 

je dois définir deux nouvelles zones, une pour la résolution interne et une pour la résolution interne inverse 

le fichier named.conf final du résolveur doit ressembler à ceci  

![image](https://github.com/user-attachments/assets/58c835b4-fc2b-4549-9040-ba98d58850aa)

* test de résolution interne et résolution interne inverse ✔

![image](https://github.com/user-attachments/assets/af9b0297-641d-4df5-8eb3-0fe2eacf2b5c)

