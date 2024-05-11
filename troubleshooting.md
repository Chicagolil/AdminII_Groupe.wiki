#  Identification du problème : 

- Lors de la mise en place d'un site web dynamique sur notre VPS, nginx est censé donner une page PHP qui se connecte à la db MariaDB. Les services nginx et PHP sont exécutés dans des conteneurs Docker séparés. Problème rencontré : La page PHP ne se charge pas et le navigateur affiche une erreur 502 Bad Gateway.

# Outils de diagnostic utilisés : 

- Logs Docker : Pour inspecter les sorties et les messages d'erreur des conteneurs nginx et PHP