# <Troubleshooting Situation-Web-2>
Auteur(s) :Audrey Ravalison
Date :23/12/25
Usage des IAGs :Correction orthographique et reformulation.

## 1. Bug Report
Le serveur gère deux virtual hosts : www.woodytoys.lab et blog.woodytoys.lab.
L’accès au site principal www.woodytoys.lab présente un problème au niveau de la résolution de la page par défaut.
L’URL http://www.woodytoys.lab ne s’affiche pas, ce qui indique une erreur côté serveur ou page introuvable. En revanche, l’URL http://www.woodytoys.lab/index.html est parfaitement fonctionnelle et affiche correctement la page d’accueil. 
Le site blog.woodytoys.lab fonctionne parfaitement et ne montre aucun problème similaire.

Le résultat attendu est normalement quand un utilisateur se connecte à http://www.woodytoys.lab, le serveur web devrait charger automatiquement la page index.html comme page par défaut, sans nécessiter de spécification dans l'URL.

## 2. Collecte des symptômes
Pour commencer , on démarre tout pour s'assurer que tout fonctionne correctement.
Tout d'abord, nous activons le serveur DHCP afin d'assurer l'attribution dynamique des adresses IP aux appareils du réseau, grâce à la commande "dhcpd -d".
Ensuite, nous activons le service DNS pour garantir la résolution des noms de domaine, y compris www.woodytoys.lab et blog.woodytoys.lab. Et le soa avec l'instruction « named -g ».

Le service Apache est démarré dans l’environnement web afin de rendre les sites accessibles via un navigateur.
Cette étape est indispensable car sans serveur web actif, aucun site ne peut être affiché, même si les fichiers existent sur le serveur.

On se place dans le répertoire contenant les fichiers de configuration d’Apache. => cd /etc/apache2
On affiche les fichiers et dossiers présents pour vérifier la structure de configuration d’Apache. => ls
Un script de configuration corrective est lancé pour réparer ou modifier automatiquement certains réglages d’Apache. => ./repair-config.sh
Suite à l'exécution du script, on recheck le contenu du dossier pour voir les nouveaux changements. => ls
Une fois la configuration vérifiée et corrigée, Apache est démarré afin de rendre les virtuals hosts accessibles. =>  apache2ctl start
<img width="1241" height="786" alt="Capture d’écran 2025-12-15 140459" src="https://github.com/user-attachments/assets/83a87e93-f684-4f29-8e5e-507261c1981d" />



Via le directeur, ou l'atelier j'ai tenté de me connecté à http://blog.woodytoys.lab avec: "links  http://blog.woodytoys.lab ". Le message bienvenue apparait, illustrer dans la photo ci-dessous.
<img width="835" height="590" alt="image" src="https://github.com/user-attachments/assets/f39f43a2-0e21-4134-96f4-1bad0a4e5f7d" />


Ici , j'ai tenté de me connecté à www.woodytoys.lab avec: "links http://www.woodytoys.lab". En haut, à droite est marqué 404 Not Found ; qui signifie qu'il y a un problème dans le chemin ou la configuration.
<img width="829" height="592" alt="image" src="https://github.com/user-attachments/assets/2c7497c0-181d-4850-9d55-01f7f2118b89" />

Pourtant quand je me connecte avec "http://www.woodytoys.lab/index.html", ça fonctionne.

Ensuite j'ouvre Wireshark à partir du directeur et je lance une capture. Je tente de faire un ping vers www.woodytoys.lab et je constate que tout marche bien, mais vers blog.woodytoys.lab le ping échoue.

<img width="1493" height="828" alt="image" src="https://github.com/user-attachments/assets/bbb6057c-b9e8-4fdb-9c21-e986dbaa5f2a" />


 
Voici un résumé des indices technique du problème:

L’accès à http://www.woodytoys.lab retourne une erreur 404 Not Found. L’accès à http://www.woodytoys.lab/index.html fonctionne correctement. Le serveur Apache est actif, le DNS et le réseau fonctionnent normalement, le blog n’est pas affecté.
En conclusion, ces éléments montrent donc que : le serveur fonctionne, le fichier existe, Apache cherche un mauvais fichier par défaut. Lors de l’analyse du contenu du répertoire du site : "/var/www/html/www" puis ls ,Un seul fichier est présent : index.html. Il n’existe aucun fichier home.html dans ce répertoire.

Outils utilisés :

### Wireshark 
### Ping
### Netstat
### netstat -nltpu (pour voir quel port était utiliser par apache(80))
### nslookup

<img width="1089" height="736" alt="Capture d’écran 2025-12-15 144057" src="https://github.com/user-attachments/assets/2c026dd4-f6ff-4eba-a2a2-e630057b1ac8" />
<img width="833" height="242" alt="image" src="https://github.com/user-attachments/assets/bdfb745f-51dc-42ad-aae1-98f7f11866dd" />



## 3. Identification et description du problème

Dans le fichier de configuration du virtual host : /etc/apache2/sites-available/www-woodytoys.lab.conf. La configuration; DirectoryIndex home.html Apache tente de charger home.html lors de l’accès à la racine du site. Or, ce fichier n’existe pas, ce qui provoque l’erreur 404. Quand l’URL précise index.html, Apache trouve le bon fichier et l’affiche correctement. 

<img width="882" height="605" alt="image" src="https://github.com/user-attachments/assets/a706141e-2b57-4933-bbf5-ad13e53823f6" />


## 4. Proposition de solution

On a donc modifié la configuration dans le fichier /etc/apache2/sites-available/www-woodytoys.lab.conf et on a remplacer DirectoryIndex home.html par DirectoryIndex index.html.
La source du problème était donc bien dans la configuration et non le serveur ; cela était dû à une incohérence entre la configuration du virtual host et le contenu réel du répertoire du site. Après la correction, l'accès au site principal a été rétabli.

Validez votre résolution :
donnez les commandes à utiliser pour prouver que le bug est résolu.
montrer une preuve (screenshot) que c'est bien le cas
