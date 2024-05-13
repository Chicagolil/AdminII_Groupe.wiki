#  Identification du problème : 

* Lors du passage de http au https du tp6, nous nous sommes rendu compte d'un problème. La page www.l2-3.ephec-ti.be marchait bien et était sécuriser en https. Mais le problème réside sur la page blog.l2-3.ephec-ti.be qui elle marchait bien jusqu'à là et qui affichait comme texte "blog". Après avoir configuré nginx en https nous nous sommes donc rendu compte d'un problème sur la page blog. En entrant http://blog.l2-3.ephec-ti.be on atteris sur un 404 not found ou en tappant https://blog.l2-3.ephec-ti.be on arrive sur la meme page que le www alors que l'index html de blog contient toujours "blog".

<br>
<img width="1241" alt="Capture d’écran 2024-05-13 à 22 51 19" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/1e5bd6f9-cb93-4c45-bf66-9721833b0f0d">
<img width="944" alt="Capture d’écran 2024-05-13 à 22 51 32" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/9cbc4d37-4ace-46c4-b6ec-7efb60ed092e">
<img width="401" alt="Capture d’écran 2024-05-13 à 22 50 44" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/1adb4853-6a99-4024-8edd-f44299255974">

<br>


# Identification des outils permettant la collecte des symptômes

* On va d'abord voir sur wireshark ce qu'il se passe quand on veut accèder à blog.l2-3.ephec-ti.be ou à https://blog.l2-3.ephec-ti.be

<br>
<img width="1226" alt="Capture d’écran 2024-05-13 à 23 21 57" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/545e4cc1-7a19-4605-b3a6-2f65f2770587"> <br>

* Au niveau de blog.l2-3.ephec-ti.be on voit qu'on recoit un 404 not found comme indiqué dans le navigateur.


* Ensuite on va aller voir avec un dig pour voir si le probleme ne se trouve pas au niveau du dns <br>
<img width="611" alt="Capture d’écran 2024-05-13 à 23 35 43" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/0f312fd2-40a8-48ca-beda-ce818e20cccd"> <br>

* On peut voir que l'on recoit bien une réponse correcte des 2 cotés et que le problème ne se trouve donc pas la.
Status: NOERROR - Cela indique que la requête DNS a été résolue sans erreur. Le serveur DNS a réussi à trouver un enregistrement correspondant à votre requête.
* ANSWER: 1 - Cela signifie qu'il y a une réponse dans la section des réponses de la requête DNS. Un enregistrement A a été retourné, ce qui signifie que le nom de domaine a été correctement résolu en une adresse IP.


* On va aller voir dans le container nginx si le fichier index.html est toujours la ce qui est le cas et voici ce qui devrait s'afficher.

<br>
<img width="326" alt="Capture d’écran 2024-05-13 à 23 47 10" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/e6f99b10-9f99-4279-a75b-23c0cc722d5e">

* On peut aussi aller voir dans les logs nginx et dans le error.log aucune erreur ne s'affiche cela est donc très bizarre.


* On va donc utiliser curl pour voir les en-têtes de réponse et suivre les redirections car c'est clairement ce qu il se passe dans notre cas:
-Avec http://blog.l2-3.ephec-ti.be <br>
<img width="525" alt="Capture d’écran 2024-05-13 à 23 53 40" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/93e474c4-b087-4701-9d79-9b3fd3145589"> <br>

- Avec https://blog.l2-3.ephec-ti.be <br>
<img width="796" alt="Capture d’écran 2024-05-13 à 23 54 07" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/c38c467f-8647-4f06-a5bd-b23154798354"> <br>

* Utilisation d'une ia: Pour pouvoir analyser les 2 réponses ci-dessus j'ai entré celle ci sur chatgpt qui m'a répondu ceci: <br> <br>
<img width="789" alt="Capture d’écran 2024-05-14 à 00 05 35" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/9d1cd650-a053-4bc6-9b77-de4125ab8771"> <br> <br>

-Bon évidemment cela ne prend pas en compte que meme si la requete https réussit celle-ci renvoie la page de www mais cela est une bonne piste concernant le problème. On va donc aller voir la configuration nginx pour voir ce qui ne va pas.

* Premièrement on va analyser la configuration avec l'outil gixy qui permet de vérifier d'éventuelles erreurs dans la configuration nginx <br> 
<img width="709" alt="Capture d’écran 2024-05-14 à 00 16 14" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/bc2454ee-ffa9-43d9-bc17-1d27ee6d608f"> <br>

- On peut voir que rien n'est trouvé.

* On va ensuite aller voir le fichier nginx.conf <br>
<img width="844" alt="Capture d’écran 2024-05-14 à 00 19 37" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/72b03cc0-b338-4738-8d8b-7da45834a4e6">
<br> <br>


* **--> On peut donc voir que dans le fichier au niveau de blog cela n'a pas été configuré pour la redirection de tout le trafic du port 80 vers le port 443 (https) car en effet en ayant juste suivi ce qui était mis dans le tp nous ne l'avions juste configuré qu'au niveau de www...** <br> <br> <br>
<img width="767" alt="Capture d’écran 2024-05-14 à 00 23 07" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/9f6061c9-8bf3-44bd-bd65-e9facc251b31"> <br>

# Résolution

* On va donc modifier le fichier nginx.conf au niveau de blog et faire la meme config que www et normalement cela devrait marcher! 

<img width="845" alt="Capture d’écran 2024-05-14 à 00 25 01" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/657e644f-1087-4d70-a6b4-5115b53ef0de">
<img width="743" alt="Capture d’écran 2024-05-14 à 00 26 41" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/e82b5712-5b88-4009-a800-d3c7c88013c5">


On peut voir que ca marche et que la page blog.l2-3.ephec-ti.be s'affiche bien avec bienvenue dans blog! La modification de la configuration Nginx a résolu le problème efficacement, permettant à blog.l2-3.ephec-ti.be d'ouvrir son contenu correctement sous HTTPS. 


