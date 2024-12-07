# Rapport fait le 07/12/24 par DEVROYE Lilian et ADAM Edouard 


# Situation 1

## Identification du problème 
L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même! 

On va vérifier tout ça 
* démarrer tout les services ✔️ 

![Screenshot_47](https://github.com/user-attachments/assets/19ca2a95-5070-4b96-82e0-f4494d74a38d)

* démarrer le serveur web ✔️

![Screenshot_49](https://github.com/user-attachments/assets/5d497334-6c62-4688-b399-3901f4ff9115)

* atteindre www.woodytoys.lab avec links http://www.woodytoys.lab depuis un client ✔️

![Screenshot_50](https://github.com/user-attachments/assets/018963d0-96ad-4061-aa06-3a5c36b01405)

* atteindre blog.woodytoys.lab avec links http://blog.woodytoys.lab depuis un client ❌

![Screenshot_50](https://github.com/user-attachments/assets/018963d0-96ad-4061-aa06-3a5c36b01405)

## Collecte des symptômes 

* capture wireshark entre www et switch et links http://blog.woodytoys.lab depuis un client

**on voit sur la requête http que le champ host dans l'en-tête montre qu'on essaie de demander la page blog.woodytoys.lab 
ça veut dire qu'on écarte le soucis lié au dns interne**

![Screenshot_51](https://github.com/user-attachments/assets/6b435f21-9c0f-4f65-bdc6-68394fd4df7f)



* observation des ports d'écoute avec netstat -nltp 

**on voit bien ici qu'il écoute sur le port par défaut de http et qu'il n'y a pas de discrimination vis-à-vis des adresses Ip**

![Screenshot_52](https://github.com/user-attachments/assets/58e30923-57d6-4935-9293-f5c8ebae9ea8)



* outils curl et netcat non disponible sur la VM

![Screenshot_45](https://github.com/user-attachments/assets/0fafa9c0-15b7-49e6-8dee-64c503d436df)

* vérifier les logs de blog.woodytoys.lab 

**pas de logs du tout ici**

![Screenshot_46](https://github.com/user-attachments/assets/6d8df9c2-6016-4bb2-84e2-6c6f5b97e06a)



*  Validation des configurations serveur 

**la configuration ne présente aucun problème**

![Screenshot_47](https://github.com/user-attachments/assets/f7a02efb-d956-4f72-99fa-f49487f2bdbb)


* Vérification de la configuration des Virtual Hosts
**:8000 blog.woodytoys.lab** : Ce Virtual Host écoute sur le port 8000 au nom de blog.woodytoys.lab
**:80 www.woodytoys.lab** : Ce Virtual Host écoute sur le port 80 au nom de www.woodytoys.lab

![Screenshot_48](https://github.com/user-attachments/assets/c0c05131-cb45-43cc-8868-220f531933b7)


## Description du problème 

On a donc identifié le soucis, le site qu'on essaie d'atteindre n'écoute pas sur le port par défaut, il écoute sur le port 8000, ce qui veut dire que quand on fait une requête ex : links http://blog.woodytoys.lab, on arrive pas à l'atteindre puisque il va utiliser le port 80 qui est celui par défaut


## Proposition de solution 

### 1ère solution : spécifier le port dans la requête 
**Ici on voit bien que ça fonctionne mais cette solution n'est pas optimal pour l'utilisateur qui n'est pas censé savoir sur quel port écoute le site qu'il essaie de joindre**

![Screenshot_49](https://github.com/user-attachments/assets/eb02198e-2027-4739-aa8e-c1600871f9c2)

![Screenshot_49](https://github.com/user-attachments/assets/7da942f1-a80b-4b02-a966-73ff76f2f702)

### 2ème solution : changer le port d'écoute du site web 
**Ici on fait du virtual hosting par nom, donc ça n'a pas de sens de mettre les sites qu'on hébérge sur des ports différents, donc on va faire en sorte d'hébérger blog.woodytoys.lab et www.woodytoys.lab sur le port 80** 

**Pour ça il faut modifier le fichier /etc/apache2/sites-available/blog-woodytoys-lab.conf et remplacer 8000 par 80:**

**Redémarrer apache : service apache2 reload**

![Screenshot_51](https://github.com/user-attachments/assets/154b9949-4452-46b1-b07e-a1c17f031ca3)


test (links http://blog.woodytoys.lab) ✔️

![Screenshot_50](https://github.com/user-attachments/assets/29a3d580-4b8a-45c7-9ac6-d61011361660)


# Situation 2

## Identification du problème 

## Collecte des symptômes 

## Description du problème 

## Proposition de solution 
