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

* **Hacking** : Normalement seuls les membres de ce groupe peuvent se connecter sur le vps de léon. Mais un hackeur pourraient exploiter une faille de sécurité et réussir à se connecter au vps de léon ce qui pourrait causer des dommages et la perte des différents services ou encore utiliser celui-ci à ses fins. Il est donc primordial de sécuriser la gestion des accès au vps.

Vulnérabilités<br>  --> Faiblesses dans les configurations des services qui permettent des accès non autorisés.<br>
                --> Utilisation de mots de passe faibles qui peuvent être facilement devinés ou craqués par des attaques de force brute.<br>
                --> Absence de mises à jour régulières du système, laissant des failles de sécurité non corrigées.

* **Ddos** : elle vise à rendre une machine ou un réseau indisponible en inondant le serveur de requetes. Une attaque peut rendre le vps complètement hs et cela enleveraient la disponibilité de  tous les services et applications qui sont dessus.

Vulnérabilités<br>  --> Capacité de bande passante insuffisante pour gérer une attaque DDoS.<br>
                --> Manque de solutions de gestions pour filtrer le trafic illégitime avant qu'il n'atteigne le serveur.<br>
                --> Absence de redondance dans les configurations réseau

* **Virus** : Si un virus venait à etre sur le vps, il pourrait corrompre ses données ainsi que servir de propogation à ce virus vers d'autres systèmes. Il est donc primordial que cela n'arrive pas

Vulnérabilités<br>   --> Absence de logiciels antivirus ou de détection d'intrusion sur le VPS pour identifier et stopper les virus.<br>
                 --> Faible segmentation du réseau, permettant à un virus de se propager facilement via d'autres réseaux connectés.<br>
                 --> Manque de restrictions sur les types de fichiers pouvant être téléchargés ou exécutés sur le serveur.<br>

### Serveur Mail

* **Spoofing** : cela consiste à envoyer des messages depuis une adresse email qui semble être fiable, mais qui ne l'est pas. Le risque est donc de tromper les gens.

Vulnérabilités<br> --> Mauvaise vérification des signatures d'authentification dans les en têtes des mails.<br>
               --> Absence de politiques strictes de validation des adresses ( DMARC, DKIM,).

* **Ddos** : comme expliquer ci-dessus, les attaques ddos visent à rendre un service et dans notre cas un serveur de messagerie indisponible en faisant une surcharge de trafic. Cela empêche les utilisateurs d'accéder au service de messagerie.

Vulnérabilités<br> --> Capacité de traitement insuffisante pour gérer les pics de trafic anormaux.<br>
               --> Faible capacité de filtrage et de blocage des requêtes anormales.

* **Spam**: le spam n'est pas forcément dangereux mais cela peut encombrer les boîtes de réception et masquer les communications importantes, en plus de potentiellement contenir des virus ou autres.

Vulnérabilités<br> --> Configuration inadéquate des filtres anti-spam permettant aux spams de passer.<br>
               --> Pas de surveillances des activitées spam suspecte.

* **Confidentialité et intégrité des données**: Avec des protocoles de messagerie comme SMTP, POP3 et IMAP sont utilisé, les données sont envoyées en clair, ce qui expose les communications à des risques d'interception et de consultation par des tiers.

Vulnérabilités<br> --> Transmission de données en clair via des protocoles non sécurisés (SMTP, POP3, IMAP sans TLS).<br>
               --> Stockage des e-mails sans chiffrement, exposant les données à des accès non autorisés.

* **Man in the middle** : le hackeur va intercepter la communication entre deux personnes sans qu elles ne s'en rendent compte. Celui-ci peut lire, modifier et rediriger les données, compromettant donc la confidentialité et l'intégrité de celle-ci.

Vulnérabilités<br> --> Absence de chiffrement de bout en bout.

* **controle d'accès** : Cela va définir qui peut accéder à tels informations sur un serveur de messagerie. Il faut donc empecher l'accès non autorisé au mail et aux données personelles 

Vulnérabilités<br> --> Mauvaise gestion des autorisations sur les boîtes aux lettres.<br>
               --> Mauvaise configurations du serveur.


### Serveur Web

* Ddos

* injection sql

* Cross-site scripting

* Controle d'accès


