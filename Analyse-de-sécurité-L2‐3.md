### Membres du groupe

**Noppe Hugo** **NoppeHugo**

**De Ryckel Léon** **leonderyckel**

**Devroye Lilian** **Chicagolil**

**Derruine Gaspard** **MonsieurLoki**

# Identification des biens 

### Shéma logique

<img width="619" alt="Sans titre" src="https://github.com/Chicagolil/AdminII_Groupe/assets/61213088/a09855a3-c22c-4a69-8d77-aea8659e3c0d">

<img width="502" alt="Sans titre2" src="https://github.com/Chicagolil/AdminII_Groupe/assets/61213088/1433bbb6-fbbd-4cc8-b416-a6e79ac7e253">

Sur le shéma vous pouvez retrouver 
-Nos Routeurs
-Nos ordinateurs
-Le pare feu qui protège le vps
-Notre vps et nos répertoires contenant notre structure détaillée
-Les ports sont également listés pour une meilleure compréhension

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

* 3 Container Docker : 
- un pour le service nginx qui sera le seul accessible depuis l'extérieur. C'est de la que les utilisateurs pourront consulter nos sites. Ceux-ci sont disponible en https via le port 443. Il est donc indispensable que celui-ci soit toujours disponible car ils communiquent avec les 2 autres containers étant la db et le php
- Ensuite, nous avons un container pour la db qui va gèrer tous ce qui touche à notre base de données maria db. Celui-ci est seulement accessible depuis notre serveur web.
- Enfin, nous avons le container php comme nginx n'execute pas directement du php, nous devons executer ce conteneur qui va gèrer cela pour lui. Le script php qu'il contient va entre autre se connecter à la db pour afficher la table des produits.

### Serveur Dns

* Sous domaine l2-3.ephec-ti.be

* les fichiers de configuration

### Base de données MariaDB : 
* Les données c'est le petit protégé de la famille, c'est un des assets le plus important pour une entreprise, elle peut contenir le noyau même de ce qu'est l'entreprise comme les données clients, les transactions financières, les informations de produits et j'en passe ... 

* La fuite ou le vol de ces données pourrait conduire à des conséquences désastreuses pour l'entreprise, c'est pourquoi il faut absolument protéger leur intégrité, leur disponibilité et leur confidentialité. 



# Identification des Vulnérabilités et menaces

### Vps

* **Accès non-authorisé** : Normalement seuls les membres de ce groupe peuvent se connecter sur le vps de léon. Mais quelqu'un de mal intentionné pourrait exploiter une faille de sécurité et réussir à se connecter au vps de léon ce qui pourrait causer des dommages et la perte des différents services ou encore utiliser celui-ci à ses fins. Il est donc primordial de sécuriser la gestion des accès au vps.

Vulnérabilités<br>  --> Faiblesses dans les configurations des services qui permettent des accès non autorisés.<br>
                --> Utilisation de mots de passe faibles qui peuvent être facilement devinés ou craqués par des attaques de force brute.<br>
                --> Absence de mises à jour régulières du système, laissant des failles de sécurité non corrigées.

* **Dos** : elle vise à rendre une machine ou un réseau indisponible en inondant le serveur de requetes. Une attaque peut rendre le vps complètement hs et cela enleveraient la disponibilité de  tous les services et applications qui sont dessus.

Vulnérabilités<br>  --> Capacité de bande passante insuffisante pour gérer une attaque DDoS.<br>
                --> Manque de solutions de gestions pour filtrer le trafic illégitime avant qu'il n'atteigne le serveur.<br>
                --> Absence de redondance dans les configurations réseau

* **Virus** : Si un virus venait à etre sur le vps, il pourrait corrompre ses données ainsi que servir de propogation à ce virus vers d'autres systèmes. Il est donc primordial que cela n'arrive pas


Vulnérabilités<br>   --> Absence de logiciels antivirus ou de détection d'intrusion sur le VPS pour identifier et stopper les virus.<br>
                 --> Faible segmentation du réseau, permettant à un virus de se propager facilement via d'autres réseaux connectés.<br>
                 --> Manque de restrictions sur les types de fichiers pouvant être téléchargés ou exécutés sur le serveur.<br>

* **Attaques brut force** : Technique rudimentaire mais couramment utilisée qui consiste à forcer un accès sur une propriété protégée par un mot de passe en utilisant des programmes qui vont tester toutes les possibilités, plusieurs millions de combinaisons par seconde, sans politique de gestion efficace ou de connexion par clé ssh, ce n'est qu'une question de temps et de patience pour trouver le bon mot de passe. 

* **Vol de clé privé ssh** : Cette clé est unique pour chaque clé générée, il ne devrait y avoir qu'un seul utilisateur pour celle-ci est donc par définition le vol ou la fuite de cette clé risque très probablement de compromettre l'étanchéité du vps aux accès non authorisés.

* **Attaques par scan de ports** : Les cyberattaquants utilisent souvent des scans de ports pour identifier quels services réseau sont exposés sur un serveur. Chaque service écoutant sur un port peut potentiellement avoir des vulnérabilités non découvertes ou non corrigées. Certains types de malware se propagent en exploitant les services accessibles via des ports ouverts. Si un service vulnérable écoute sur un port ouvert, cela pourrait faciliter l'entrée et la propagation de logiciels malveillants dans le réseau.




* **Escaladation privilege**: Technique utilisée par les attaquants pour obtenir des droits d'accès plus élevés sur un système que ceux qui leur sont initialement accordés. Cette menace est particulièrement préoccupante car elle permet à un attaquant, une fois dans le système, de s'étendre au-delà de ses permissions initiales et potentiellement de prendre le contrôle total du système. Voici quelques aspects clés de cette menace dans le contexte de la cybersécurité :

Types d'escalade de privilèges: 

- Escalade verticale (aussi appelée élévation de privilèges) : L'attaquant, opérant initialement avec des droits d'utilisateur standard, acquiert des droits d'administrateur ou de superutilisateur.

- Escalade horizontale : L'attaquant étend ses privilèges au niveau utilisateur, accédant à des comptes d'autres utilisateurs ayant les mêmes niveaux de privilèges mais qui peuvent contrôler d'autres informations ou fonctionnalités.

### Serveur Mail

* **Spoofing** : cela consiste à envoyer des messages depuis une adresse email qui semble être fiable, mais qui ne l'est pas. Le risque est donc de tromper les gens.

Vulnérabilités<br> --> Mauvaise vérification des signatures d'authentification dans les en têtes des mails.<br>
               --> Absence de politiques strictes de validation des adresses ( DMARC, DKIM,).

* **Dos** : comme expliquer ci-dessus, les attaques dos visent à rendre un service et dans notre cas un serveur de messagerie indisponible en faisant une surcharge de trafic. Cela empêche les utilisateurs d'accéder au service de messagerie.

Vulnérabilités<br> --> Capacité de traitement insuffisante pour gérer les pics de trafic anormaux.<br>
               --> Faible capacité de filtrage et de blocage des requêtes anormales.

* **Spam**: le spam n'est pas forcément dangereux mais cela peut encombrer les boîtes de réception et masquer les communications importantes, en plus de potentiellement contenir des virus ou autres.

Vulnérabilités<br> --> Configuration inadéquate des filtres anti-spam permettant aux spams de passer.<br>
                   --> Pas de surveillances des activitées spam suspecte.

* ** Atteinte à la Confidentialité et intégrité des données**: Avec des protocoles de messagerie comme SMTP, POP3 et IMAP sont utilisé, les données sont envoyées en clair, ce qui expose les communications à des risques d'interception et de consultation par des tiers.

Vulnérabilités<br> --> Transmission de données en clair via des protocoles non sécurisés (SMTP, POP3, IMAP sans TLS).<br>
               --> Stockage des e-mails sans chiffrement, exposant les données à des accès non autorisés.

* **Man in the middle** : le hackeur va intercepter la communication entre deux personnes sans qu elles ne s'en rendent compte. Celui-ci peut lire, modifier et rediriger les données, compromettant donc la confidentialité et l'intégrité de celle-ci.

Vulnérabilités<br> --> Absence de chiffrement de bout en bout.

* **controle d'accès** : Cela va définir qui peut accéder à tels informations sur un serveur de messagerie. Il faut donc empecher l'accès non autorisé au mail et aux données personelles 

Vulnérabilités<br> --> Mauvaise gestion des autorisations sur les boîtes aux lettres.<br>
               --> Mauvaise configurations du serveur.



### Serveur Web

* **Dos** : dans ce cas ci il existe plusieurs types d'attaques par surcharge : l'attaquant peut surcharge de la structure des documents. Il peut surcharger les documents eux-meme en augmentant leurs tailles. Ou il peut encore comme expliquer ci dessus créer une surcharge de trafic.

Vulnérabilités <br>

 --> Pas assez de bande passante: comme Les services web, dépendant fortement de la disponibilité du réseau et des ressources du serveur, ils peuvent être incapables de gérer les volumes élevés de trafic générés pendant une attaque DDoS.<br>
--> Absence de solutions de mitigation et de filtration des attaques DDoS : Sans outils appropriés pour filtrer et atténuer le trafic malveillant, notre services web est vulnérable aux attaques.<br>
--> Manque de redondance et de failover : Une infrastructure de service web sans redondance adéquate ou de failover risque de ne pas pouvoir maintenir le serveur web actif lors d'une attaque DDoS. 

* **injection sql** : le but ici est d'injecter une version modifiée du code sql. Ces commandes peuvent modifier ou détruire des données, voler des informations, ou obtenir un contrôle non autorisé de la db.
Vulnérabilités <br> 

--> Faiblesses dans le filtrage ou la validation des entrées permettant l'insertion de code SQL malveillant dans les formulaires ou les requêtes URL.
--> Utilisation de logiciels ou de frameworks ancien qui ne disposent pas de protections contre les injections SQL.<br> 
--> Absence des privilèges minimum ou de restriction dans la db, permettant de faire ce que l'on veut dessus.

* **Cross-site scripting** : Le cross-site scripting est une vulnérabilité dans les applications web qui permet à un attaquant d'injecter du code js dans les pages des utilisateurs. Ceci peut être utilisé pour voler des informations ou bien rediriger vers des sites malveillants.

Vulnérabilités <br>
--> Manque de validation des entrées utilisateur permettant l'insertion de scripts malveillants dans nos pages web.<br>
--> Mauvaise configuration des en-têtes HTTP de sécurité qui peuvent prévenir les attaques Crosse-site.


* **Controle d'accès**: Une gestion mauvaise du contrôle d'accès peut permettre à des utilisateurs non autorisés d'accéder à des informations sensibles ou d'exécuter des actions qui devraient être restreintes.

Vulnérabilités <br>
--> Contrôle d'accès insuffisant ou mal configuré qui ne restreint pas l'accès aux ressources sensibles du serveur.<br>
--> Mauvaise gestion des sessions et des authentifications, permettant des usurpations d'identité ou des accès non autorisés.<br>
--> Manque de mécanismes de vérification et de validation des droits utilisateur avant l'accès aux fonctions critiques.

* **confidentialité/intégrité des données**: Les vulnérabilités de chiffrement sur les serveurs Web peuvent mettre en péril la confidentialité et l'intégrité des données échangées entre les serveurs et les clients.

Vulnérabilités <br>

--> Transmission de données en clair, permettant à un attaquant d'intercepter facilement ces données.
-- >Absence de chiffrement rendant les communications vulnérables à des modifications non autorisées.


### Dns

* **Dos (déni de service)**: Une attaque par déni de service sur un serveur DNS consiste à inonder ce serveur de requêtes excessives dans le but de saturer ses ressources, le rendant ainsi incapable de répondre aux requêtes légitimes.

Vulnérabilités <br>
--> Capacité de bande passante insuffisante pour absorber le volume de trafic généré par l'attaque ou qui est vulnérable à l'amplification.<br>
--> Manque de mesures de sécurité pour filtrer et limiter le trafic dns suspect.

* **Spoofing**: le spoofing DNS est une technique par laquelle un attaquant déguise ses requêtes ou ses réponses DNS afin de tromper les utilisateurs ou les systèmes en leur faisant croire qu'ils communiquent avec un serveur légitime.

Vulnérabilités <br>
--> Non-vérification ou validation insuffisante de l'authenticité des réponses DNS.<br>
--> Manque d'implémentation de sécurités telles que DNSSEC qui aide à authentifier les sources des données DNS.

* **cache poisoning:** C'est une attaque où des données malveillantes sont insérées dans le cache DNS d'un résolveur, ce qui cause le renvoi de réponses incorrectes aux utilisateurs.

Vulnérabilités <br>
--> Configuration inadéquate du cache DNS qui ne vérifie pas correctement l'intégrité des données <br>
--> Faiblesse dans le mécanisme de sécurité qui permet aux attaquants de remplacer le cache par des données altéré.

* **Tunneling Dns** :  c'est une technique qui permet de faire passer des données à travers un firewall en les cachants dans des échanges DNS. Par exemple, des commandes pourraient être intégrées dans des réponses DNS pour prendre le contrôle d'un système.

Vulnérabilités <br>
--> Surveillance insuffisante du trafic DNS qui permet de masquer et transférer des données malveillantes.<br>
--> Configuration des serveurs DNS qui n'imposent pas de restrictions sur les types de données pouvant être transmises via DNS.


* **Man in the middle** : Dans une attaque Man in the Middle sur le DNS, un attaquant intercepte et potentiellement modifie les communications entre un utilisateur et un serveur DNS dans le but de rediriger l'utilisateur vers des sites malveillants ou de voler des informations.
Vulnérabilités <br>

--> Transmission de requêtes DNS en clair sans chiffrement, permettant leur interception facile.<br>
--> Manque de mesures de sécurité pour authentifier ou sécuriser les communications entre les clients et les serveurs DNS.

### Social engineering 

Des manipulateurs mal intentionnés pourraient essayer de tromper et de manipuler des gens qui ont quelconque privilège ou accès sur ce VPS pour en tirer parti comme récupérer des informations confidentielles, réaliser des actions visant à compromettre la sécurité de l'infrastructure. L'ingénierie sociale a l'avantage, si bien exécutée, de contourner nombre de dispositifs de sécurité et d'être plus discrète que d'autres attaques plus classique qui "laissent des traces". 

Le social engineering peut prendre beaucoup de formes mais les techniques les plus récurrentes sont : 

* **Phishing** : Les attaquants envoient des e-mails qui semblent provenir de sources légitimes pour inciter les utilisateurs à fournir des informations sensibles ou à cliquer sur des liens malveillants.

* **Pretexting** : L'attaquant crée un scénario faux mais plausible pour obtenir des informations nécessaires à l'accès non autorisé.

* **Baiting** : Des dispositifs physiques comme des clés USB sont utilisés comme leurres. Lorsqu'ils sont connectés à un réseau, ils peuvent libérer des logiciels malveillants.

* **Quid pro quo** : Promesse d'un avantage en échange d'informations, souvent en se faisant passer pour un technicien de support technique.

Cependant, cette vulnérabilité est minimisée dans notre cas étant donné que on connait tout les membres du groupe personnellement.
Par contre dans le même genre, dans les "failles humaines", on retrouve aussi tout les dangers liés aux dégâts que peut faire une personne interne aux services à protéger, que ce soit des conséquences liées à une erreur de manipulation ou un acte délibéré de la part d'un membre de l'équipe... 
# Analyse des risques

## VPS

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | Dos | Moyenne | Élevé | Elevé | pare-feu, répartition | 
| 2 | Sécurisation de l'accès | Moyenne | Élevé | Elevé | changement de port SSh, fail2ban, logs, clé privé/public, etc | 
| 3 | Virus | Faible | Élevé | Elevé | Élevée, restrictions type de fichiers | 

## Mail

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | Spoofing | Élevé | Moyen | Elevé | DMARC, DKIM | 
| 2 | DoS | Élevé | Élevé | Elevé | filtrage, seuils de limitation de connexion | 
| 3 | Spam | Élevé | Moyen | Moyen |  filtres anti-spam, listes de réputation |
| 4 | Atteinte Confidentialité/intégrité | Élevé | Moyen | Moyen | TLS, chiffrement de bout en bout | 
| 5 | Man in the Middle | Moyen | Élevé | Moyen |  TLS | 
| 6 | Contrôle d'accès | Moyen | Élevé | Élevé | gestion des autorisations |  

## web

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | confidentialité/intégrité | Élevé | Moyen | Elevé | Https | 
| 2 | DoS | Moyen | Élevé | Elevé | filtrage, redondance | 
| 3 | injection sql | Moyen | Moyen | Moyen |  validation des entrées, Privilège min db |
| 4 | Cross-site Scripting  | Faible | Fort | Moyen | Pare-feu, validation stricte| 
| 5 | Contrôle d'accès | Faible | Élevé | Moyen |  gestion des accès, filtrage | 

## Dns

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | DoS | Moyen | Elevé | Moyen | filtrage , limitation de trafic | 
| 2 | Spoofing | Moyen | Élevé | Moyen | DNSSEC | 
| 3 | Cache Poisoning | Faible | Moyen | Moyen |  validation des entrées |
| 4 | Tunneling  | Faible | Moyen | Moyen | restriction type de données | 
| 5 | Man in the Middle | Faible | Élevé | Élevé |  HTTPS, chiffrement | 




# Contre-Mesures pour Chaque Menace/Vulnérabilité

## VPS

### Sécurisation de l'accès

- Mettre en place une authentification forte pour l'accès SSH. Utiliser des méthodes d'authentification basées sur des clés privées/publiques, plutôt que des mots de passe simples, pour renforcer la sécurité.
- Surveiller les journaux d'accès et mettre en place des alertes pour détecter les tentatives d'accès non autorisées.
- fail2ban, un outil de sécurité qui va protéger notre serveur contre les attaques de brute-force et d'autres attaques automatisées
- Changement de port SSH : Modifier le port par défaut (22) pour l'accès SSH afin de réduire les tentatives d'accès non autorisées souvent sur le port standard.


### DDoS

- Utiliser des services de protection DDoS ou des pare-feu anti-DDoS.
- Répartir la charge sur plusieurs serveurs pour réduire l'impact des attaques DDoS.

### Virus

- Installer un logiciel antivirus sur le serveur et effectuer des mises à jour régulières de l'antivirus.
- Mettre en place des restrictions strictes sur les types de fichiers autorisés à être téléchargés ou exécutés.

### Bonne pratique

- Il est important de faire des mises à jour régulières de l'OS pour réduire les chances d'exploitation des failles connues.
- Changer le port d'écoute SSH permet de réduire les attaques automatisées ciblant souvent les ports par défaut.
- Utiliser un utilisateur avec des droits restreints pour réduire l'impact des compromissions potentielles.
- Configurer un pare-feu pour réduire la surface d'attaque et protéger contre les intrusions.
- Installer et configurer Fail2ban pour dissuader les attaques par force brute en bloquant automatiquement les adresses IP suspectes.

## DNS

### Spoofing

- Générer des clés et signer la zone DNSSEC pour garantir l'authenticité des réponses DNS en signant numériquement les enregistrements de zone.
- Configurer un résolveur pour valider le DNSSEC, assurant ainsi que les réponses DNS sont fiables et non altérées.

### Cache poisoning

- Mettre en place des mécanismes de validation des réponses DNS pour détecter les données malveillantes dans le cache.
- Limiter l'autorité des réponses DNS mises en cache pour éviter les attaques malveillantes.

### Tunneling DNS

- Utiliser des outils de surveillance du trafic DNS pour détecter les tentatives de tunneling DNS.

### Man-in-the-Middle

- Valider la clé publique via la zone parente pour renforcer la chaîne de confiance DNS et éviter les attaques de type Man-in-the-Middle.

## Serveur Web

### Injection SQL

- Mettre en place des pare-feu d'application web pour filtrer les requêtes malveillantes.

### Cross-site Scripting (XSS)

- Implémenter une validation stricte des entrées utilisateur pour bloquer les scripts malveillants.
- Utiliser des bibliothèques sécurisées offrant des protections contre les XSS.

### Contrôle d'accès

- Appliquer le principe du moindre privilège en attribuant des autorisations strictement nécessaires à chaque utilisateur.
- Mettre en place une authentification à plusieurs facteurs pour renforcer la sécurité des comptes.

### Bonne pratique

- Isoler la base de données pour limiter les attaques potentielles sur d'autres services.
- Utiliser HTTPS via un certificat auto-signé à des fins de développement mais en dehors de ça, pour la production il est indispensable de se procurer un certificat signé par une autorité de certificat tel que Let's Encrypt pour protéger la confidentialité des données transitant entre le serveur et les utilisateurs, assurant ainsi leur intégrité et leur confidentialité.

## Serveur Mail

### Spoofing

- Implémenter DMARC pour valider l'authenticité des e-mails.
- Utiliser SPF pour spécifier les serveurs autorisés à envoyer des e-mails pour notre domaine.
- Configurer DKIM pour signer numériquement les e-mails sortants.

### DoS

- Utiliser des solutions de filtrage de trafic pour bloquer les requêtes malveillantes.
- Configurer des seuils de limitation de connexion pour détecter et bloquer les connexions excessives.

### Spam

- Activer SpamAssassin pour filtrer les spams, réduisant ainsi l'exposition des utilisateurs à des e-mails malveillants et nuisibles.

## Gestion des risques résiduels et procédures de détection/réaction/récupération
### Gestion des Risques Résiduels

Pour la gestion des risques résiduels de notre infrastructure, qui inclut le serveur DNS, le serveur web et le serveur mail, les mesures suivantes seront prises :

- **Documentation des Risques Résiduels :**
  - Chaque risque résiduel, y compris ceux non mitigés par les mesures existantes ou les failles zero-day potentielles, sera documenté dans un registre 
centralisé de risques. Ce registre inclura la nature du risque, les actifs affectés, l'évaluation de l'impact potentiel, et les raisons de l'absence de contre-mesures efficaces.

- **Révision Périodique :**

  - Une révision trimestrielle des risques résiduels sera effectuée pour évaluer de nouvelles vulnérabilités et la pertinence des contre-mesures actuelles. Cette révision sera conduite par nous, les étudiants trop forts en administration.

### Procédures de Détection

- **Système de Détection d'Intrusions (IDS)**

  - Installer et configurer des IDS tels que Snort ou Suricata pour surveiller le trafic réseau entrant et sortant des serveurs DNS, web et mail. Ces systèmes aideront à détecter les activités suspectes ou malveillantes basées sur les règles prédéfinies et l'analyse comportementale.

- **Intégration des Logs :**

  - Utiliser un système SIEM pour centraliser et analyser les logs de tous les serveurs et dispositifs de sécurité, permettant une détection rapide des incidents de sécurité.

### Procédure de Réaction

- **Équipe de Réponse aux Incidents :**

  - Constituer une équipe de réponse aux incidents composée de membres formés à la gestion des crises. Cette équipe aura accès rapide aux outils nécessaires pour analyser et neutraliser les incidents.

- **Protocoles de Communication :**

  - Définir des protocoles clairs pour la communication interne et externe en cas d'incident. Cela inclut la notification des parties prenantes et la coordination avec les autorités externes si nécessaire.

### Procédure de Récupération

- **Objectifs de Récupération (RPO et RTO):**

  - Définir le Recovery Point Objective (RPO) et le Recovery Time Objective (RTO) pour chaque service critique (DNS, web, mail). Le RPO sera de 24 heures et le RTO de 4 heures, reflétant la criticité de nos opérations.

- **Plans de Reprise d'Activité (Disaster Recovery Plan) :**

  - Élaborer et maintenir un plan de reprise d'activité pour chaque service. Ce plan détaillera les étapes de basculement sur les infrastructures de backup et de restauration des données à partir de sauvegardes sécurisées.

### Exercices de Simulation

- **Planification des Exercices**

  - Fréquence : Organiser des simulations semestrielles pour couvrir divers scénarios de menaces, incluant les attaques externes, les erreurs internes, et les défaillances techniques.

  - Scénarios : Élaborer des scénarios réalistes qui reflètent les risques spécifiques à l'infrastructure de l'organisation, comme une intrusion réseau ou une perte de données critique.


- **Analyse Post-Exercice**

  - Debriefing : Réunir les participants après chaque exercice pour évaluer la performance et identifier les points d'amélioration.

  - Amélioration Continue : Actualiser les plans de réponse

## Amélioration continue 
Pour protéger le vps et les différents services dans le temps de manière optimale et dynamique, on doit mettre en place une solution d'amélioration continue. Cette solution/stratégie repose principalement sur deux piliers principaux : la veille technologique et l'analyse quotidienne du fonctionnement des systèmes. 

- **Veille Technologique :** 

En tant qu'étudiants curieux et intéressés, on se doit de suivre activement et de s'informer sur les dernières avancées de la cybersécurité. En participant par exemple à des conférences, en s'abonnant à des magazines spécialisés, et via du mentorat en collaborant avec des experts et des organismes de la sécurité informatique. On peut ainsi rester à jour sur des éventuelles nouvelles vulnérabilités, des techniques d'attaques émergentes, et des contre mesures innovantes.
 
On pourra donc adapter notre infrastructure et prévoir des changements dans l'environnement pour maintenir les services de manière viable, on pourra mieux anticiper et réagir aux menaces, optimiser nos processus et technologies, et les prises de décision basées sur les dernières informations disponibles se feront de manière plus éclairée 

- **Analyse du Fonctionnement Quotidien :** 

Il faut être au courant de ce qui se passe au sein de notre infrastructure, ce qui nécessite une surveillance proactive et une analyse rigoureuse du fonctionnement des systèmes est effectuée, et tout cela quotidiennement. On doit pour ce faire examiner régulièrement les journaux d'évènements, les alertes de sécurité, et les performances des systèmes de détection et de prévention. On doit s'apercevoir le plus rapidement possible s'il y a une anomalie, une brèche ou une défaillance pour minimiser les risques de compromission. 




