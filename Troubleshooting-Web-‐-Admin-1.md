# Rapport fait le 07/12/24 par DEVROYE Lilian et ADAM Edouard 
`Travail fait via discord`

![Screenshot_51](https://github.com/user-attachments/assets/c509238b-3460-448f-9ba7-7e6132da2a89)

# Situation 1

## Identification du problème 
L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même! 

On va vérifier tout ça 
### démarrer tout les services ✔️ 

![Screenshot_47](https://github.com/user-attachments/assets/19ca2a95-5070-4b96-82e0-f4494d74a38d)

***

### Démarrer le serveur web ✔️

![Screenshot_49](https://github.com/user-attachments/assets/5d497334-6c62-4688-b399-3901f4ff9115)

***

### Atteindre www.woodytoys.lab avec links http://www.woodytoys.lab depuis un client ✔️

![Screenshot_50](https://github.com/user-attachments/assets/018963d0-96ad-4061-aa06-3a5c36b01405)

***

### Atteindre blog.woodytoys.lab avec links http://blog.woodytoys.lab depuis un client ❌

![Screenshot_50](https://github.com/user-attachments/assets/018963d0-96ad-4061-aa06-3a5c36b01405)



## Collecte des symptômes 

### Capture wireshark entre www et switch et links http://blog.woodytoys.lab depuis un client

**on voit sur la requête http que le champ host dans l'en-tête montre qu'on essaie de demander la page blog.woodytoys.lab 
ça veut dire qu'on écarte le soucis lié au dns interne**

![Screenshot_51](https://github.com/user-attachments/assets/6b435f21-9c0f-4f65-bdc6-68394fd4df7f)

***

### Observation des ports d'écoute avec netstat -nltp 

**on voit bien ici qu'il écoute sur le port par défaut de http et qu'il n'y a pas de discrimination vis-à-vis des adresses Ip**

![Screenshot_52](https://github.com/user-attachments/assets/58e30923-57d6-4935-9293-f5c8ebae9ea8)

***

### Outils curl et netcat non disponible sur la VM

![Screenshot_45](https://github.com/user-attachments/assets/0fafa9c0-15b7-49e6-8dee-64c503d436df)

***

### Vérifier les logs de blog.woodytoys.lab 

**pas de logs du tout ici**

![Screenshot_46](https://github.com/user-attachments/assets/6d8df9c2-6016-4bb2-84e2-6c6f5b97e06a)

***

###  Validation des configurations serveur 

**la configuration ne présente aucun problème**

![Screenshot_47](https://github.com/user-attachments/assets/f7a02efb-d956-4f72-99fa-f49487f2bdbb)

***

### Vérification de la configuration des Virtual Hosts

*:8000 blog.woodytoys.lab : Ce Virtual Host écoute sur le port 8000 au nom de blog.woodytoys.lab

*:80 www.woodytoys.lab : Ce Virtual Host écoute sur le port 80 au nom de www.woodytoys.lab

![Screenshot_48](https://github.com/user-attachments/assets/c0c05131-cb45-43cc-8868-220f531933b7)


## Description du problème 

On a donc identifié le soucis, le site qu'on essaie d'atteindre n'écoute pas sur le port par défaut, il écoute sur le port 8000, ce qui veut dire que quand on fait une requête ex : links http://blog.woodytoys.lab, on arrive pas à l'atteindre puisque il va utiliser le port 80 qui est celui par défaut


## Proposition de solution 

### 1ère solution : spécifier le port dans la requête 
**Ici on voit bien que ça fonctionne mais cette solution n'est pas optimal pour l'utilisateur qui n'est pas censé savoir sur quel port écoute le site qu'il essaie de joindre**

![Screenshot_49](https://github.com/user-attachments/assets/eb02198e-2027-4739-aa8e-c1600871f9c2)

![Screenshot_50](https://github.com/user-attachments/assets/a4c220f6-6705-430a-9e7e-dad389574602)

***

### 2ème solution : changer le port d'écoute du site web 
**Ici on fait du virtual hosting par nom, donc ça n'a pas de sens de mettre les sites qu'on hébérge sur des ports différents, donc on va faire en sorte d'hébérger blog.woodytoys.lab et www.woodytoys.lab sur le port 80** 

**Pour ça il faut modifier le fichier /etc/apache2/sites-available/blog-woodytoys-lab.conf et remplacer 8000 par 80**

**Redémarrer apache : service apache2 reload**

![Screenshot_51](https://github.com/user-attachments/assets/154b9949-4452-46b1-b07e-a1c17f031ca3)

***

### Test (links http://blog.woodytoys.lab) ✔️

![Screenshot_50](https://github.com/user-attachments/assets/29a3d580-4b8a-45c7-9ac6-d61011361660)


# Situation 2

## Identification du problème 

L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment.  Le serveur gère toujours deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  

Aujourd'hui, le site http://www.woodytoys.lab refuse de s'afficher.  Par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html.  Le blog, quant à lui, ne semble pas touché par la même bizarrerie.

### Démarrer tout les services ✔️ 

![Screenshot_52](https://github.com/user-attachments/assets/9cc18cf7-a52d-406b-b58e-86a892ea42f7)

***

### Démarrer le serveur web ✔️

![Screenshot_45](https://github.com/user-attachments/assets/c6bdd7b3-a250-4f70-91e9-0c40512842a4)

***

### Atteindre blog.woodytoys.lab avec links http://blog.woodytoys.lab depuis un client ✔️

![Screenshot_46](https://github.com/user-attachments/assets/89a9e034-0cc0-4d55-b6bb-4588d2a08c55)

***

### Atteindre www.woodytoys.lab avec links http://www.woodytoys.lab/index.html depuis un client ✔️

![Screenshot_48](https://github.com/user-attachments/assets/483cd293-890f-48f3-8519-d3e9c8071e76)



### Atteindre www.woodytoys.lab avec links http://www.woodytoys.lab depuis un client ❌

![Screenshot_47](https://github.com/user-attachments/assets/c8671ac1-c817-471d-8919-7a36d5efce14)

## Collecte des symptômes 

### Capture wireshark entre www et switch et links http://www.woodytoys.lab depuis un client

**pas de soucis dans la requête (dns ok ✔️), mais regardons de plus près la réponse du serveur :**
* le serveur répond avec un statut 404 not found, ce qui signifie que c'est une erreur côté client, le serveur ne trouve pas la page que le client désire contacter

![Screenshot_45](https://github.com/user-attachments/assets/b07ff1b2-de2f-4765-ad00-a1ebda304c37)

***

### **Pas besoin de vérifier les ports puisque on a une réponse donc à priori ce n'est pas le problème**

***

###  Validation des configurations serveur 

**la configuration ne présente aucun problème**

![Screenshot_47](https://github.com/user-attachments/assets/f7a02efb-d956-4f72-99fa-f49487f2bdbb)

***

### Vérification de la configuration des Virtual Hosts

**pas de problème à première vue**

![Screenshot_47](https://github.com/user-attachments/assets/4139aa86-8406-4359-bb89-e6f8fafa884c)

***

### Vérifier les logs de www.woodytoys.lab

**Ligne 1**

**La requête est pour la ressource racine / sur le serveur web.**

**Le serveur renvoie un 404 Not Found**

![Screenshot_46](https://github.com/user-attachments/assets/58cc9083-cadd-4bdb-8df6-3f20312b7c9e)

## Description du problème 

A priori le soucis se trouve dans la configuration du virtualhost www.woodytoys.lab, il semblerait le répertoire racine du serveur n'est pas configuré pour servir un fichier par défaut ou bien mal configuré.

Vérifions cette hypothèse, en allant voir la configuration dans /etc/apache2/sites-available/www-woodytoys-lab.conf

C'est confirmé, ce virtualhost est configuré pour servir la page home.html quand on interroge la racine de ce host or le ficher s'appelle index.html


![Screenshot_48](https://github.com/user-attachments/assets/8c56e05b-c006-4ef4-97cf-da77db7c7eed)


## Proposition de solution 


On peut résoudre ce problème de plusieurs, par exemple remplacer le "home.html" par "index.html" dans le fichier de configuration de ce host, mais on va plutôt choisir de changer le nom du fichier html dans le serveur, ça fait plus de sens étant que ce fichier est censé représenter la page d'accueil du host 

* Pour ce faire, on va se rendre dans /var/www/html/www et changer le nom du fichier 

![Screenshot_49](https://github.com/user-attachments/assets/c1120651-0ae3-48a2-b98c-a1e59899a956)

***

### **Redémarrer apache : service apache2 reload**

### Test (links http://www.woodytoys.lab) ✔️

![Screenshot_50](https://github.com/user-attachments/assets/cc0e9073-7265-46ce-8d6d-0925dea5d5bf)


