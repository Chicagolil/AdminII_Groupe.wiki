## Identification des biens 

### VPS

* Nous utilisons le vps de léon pour la mise en place des différents service

* IP: 54.37.13.182


### Serveur Mail

* mail.l2-3.ephec-ti.be

* les boites mails 

### Serveur Web

* les sites webs : www.l2-3.ephec-ti.be et blog.l2-3.ephec-ti.be 

* la db 

* 3 Container Docker : 
- un pour le service nginx qui sera le seul accessible depuis l'extérieur. C'est de la que les utilisateurs pourront consulter nos sites. Ceux-ci sont disponible en https via le port 443. Il est donc indispensable que celui-ci soit toujours disponible car ils communiquent avec les 2 autres containers étant la db et le php
- Ensuite, nous avons un container pour la db qui va gèrer tous ce qui touche à notre base de données maria db. Celui-ci est seulement accessible depuis notre serveur web.
- Enfin, nous avons le container php comme nginx n'execute pas directement du php, nous devons executer ce conteneur qui va gèrer cela pour lui. Le script php qu'il contient va entre autre se connecter à la db pour afficher la table des produits.

### Serveur Dns

* Sous domaine l2-3.ephec-ti.be

* les fichiers de configuration


### Réputation

* Bien que cela est "fictif" dans le cadres de nos tp, si nous étions dans un cadre professionnel, la disponibilité de nos différents services ainsi que la protection des données seraient primordial. Nous allons donc essayer de travailler ici comme ci-nous étions dans ce cadre et que nous devions garder une réputation fiable.

## Identification des Vulnérabilités et menaces

### Vps

* Hacking : 

* Ddos :

* Virus : 


