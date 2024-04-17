## Identification des biens 

### VPS

* Nous utilisons le vps de léon pour la mise en place des différents service

* IP: 54.37.13.182


### Serveur Mail

* mail.l2-3.ephec-ti.be

* les boites mails 

* confidentialité des données

* L'intégrité des données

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



## Identification des Vulnérabilités et menaces

### Vps

* Hacking : Normalement seuls les membres de ce groupe peuvent se connecter sur le vps de léon. Mais un hackeur pourraient exploiter une faille de sécurité et réussir à se connecter au vps de léon ce qui pourrait causer des dommages et la perte des différents services ou encore utiliser celui-ci à ses fins. Il est donc primordial de sécuriser la gestion des accès au vps.

* Ddos : elle vise à rendre une machine ou un réseau indisponible en inondant le serveur de requetes. Une attaque peut rendre le vps complètement hs et cela enleveraient la disponibilité de  tous les services et applications qui sont dessus.

* Virus : Si un virus venait à etre sur le vps, il pourrait corrompre ses données ainsi que servir de propogation à ce virus vers d'autres systèmes. Il est donc primordial que cela n'arrive pas

### Serveur Mail

* Spoofing

* Ddos

* Spam


