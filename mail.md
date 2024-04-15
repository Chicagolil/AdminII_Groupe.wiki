* mise en place du RR MX mail
<img width="374" alt="Capture d’écran 2024-04-15 à 11 32 19" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/d1f240b0-8696-49e0-86ec-4bf2ca56d726">

* répertoire mail
<img width="416" alt="Capture d’écran 2024-04-15 à 11 33 31" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/59c52328-5e28-40e0-a33c-12613f34bd40">


* ajout du certificat tls dans le fichier compose du service mail
<img width="445" alt="Capture d’écran 2024-04-15 à 11 34 22" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/22d9c89f-1684-45ff-847a-a7d676124205">

* ajout d'utilisateur mail

commande: docker exec -ti mail setup email add user@l2-3.ephec-ti.be. --> ajoute l adresse user

* Record spf

<img width="303" alt="Capture d’écran 2024-04-15 à 11 41 51" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/6f5cecf0-5c8e-4299-aa69-c258ce05ed71">

* DKIM
<img width="819" alt="Capture d’écran 2024-04-15 à 11 42 57" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/cbb7c3e2-3180-4e7d-a1ec-debea653cea3">
<img width="634" alt="Capture d’écran 2024-04-15 à 11 45 51" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/280d2ec1-1403-42e8-a70e-b94ec2acc439">
<img width="262" alt="Capture d’écran 2024-04-15 à 11 46 06" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/c34b5c0c-4762-4071-a8e8-ad62189de978">


* DMARC
<img width="979" alt="Capture d’écran 2024-04-15 à 11 46 49" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/fc3ce1cb-1eaa-4595-8a94-a744598398fb">
<img width="1377" alt="Capture d’écran 2024-04-15 à 11 47 23" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/61f80b4a-6b90-44cf-abb6-fb0e2c60ba02">

* filtrage du spam

<img width="1033" alt="Capture d’écran 2024-04-15 à 11 48 31" src="https://github.com/Chicagolil/AdminII_Groupe/assets/147375760/c59d9db2-0fe5-415d-8505-cfd433e363f5">

