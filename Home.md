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
Une fois la configuration vérifiée et corrigée, Apache est démarré afin de rendre les virtual hosts accessibles. =>  apache2ctl start
<img width="1241" height="786" alt="Capture d’écran 2025-12-15 140459" src="https://github.com/user-attachments/assets/83a87e93-f684-4f29-8e5e-507261c1981d" />



Via le directeur, ou l'atelier j'ai tenté de me connecté à http://www.woodytoys.lab avec: "links  http://www.woodytoys.lab ". Le message bienvenue apparait, illustrer dans la photo ci-dessous.
<img width="835" height="590" alt="image" src="https://github.com/user-attachments/assets/f39f43a2-0e21-4134-96f4-1bad0a4e5f7d" />


Ici , j'ai tenté de me connecté à blog.woodytoys.lab avec: "links http://blog.woodytoys.lab". En haut, à droite est marqué 404 Not Found ; qui signifie qu'il y a un problème dans le chemin ou la configuration.
<img width="829" height="592" alt="image" src="https://github.com/user-attachments/assets/2c7497c0-181d-4850-9d55-01f7f2118b89" />

Ensuite j'ouvre Wireshark à partir du directeur et je lance une capture. Je tente de faire un ping vers www.woodytoys.lab et je constate que tout marche bien, mais vers blog.woodytoys.lab le ping échoue.

<img width="1493" height="828" alt="image" src="https://github.com/user-attachments/assets/bbb6057c-b9e8-4fdb-9c21-e986dbaa5f2a" />


 
Après la description du bug vient la phase d'enquête. Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré. Pour cela, à vous d'utiliser les bons outils !

Dans ce rapport, pour chaque outil utilisé :

Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres
Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu)
Donnez l'output obtenu (screenshot ou output textuel selon les circonstances)
Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse)
Liste des outils :
Dans le cadre de ce cours, vous devez autant que possible utiliser systématiquement :

Wireshark,
netstat,
les logs du/des services concernés
Selon les cas, vous pourriez aussi utiliser :

ping,
traceroute,
ip a,
dig/nslookup,
affichage de fichiers systèmes,
nmap, ...
Note : Au stade actuel, vous ne devez toujours pas aller examiner les fichiers de configuration. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.

## 3. Identification et description du problème
Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.

Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.
Exemple fictif et non technique :

Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.
J'investigue et récolte un indice : mon fils a du chocolat sur le visage
Hypothèse : mon fils a mangé le chocolat.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident.
Votre hypothèse devrait vous indiquer une erreur probable dans les configurations. Allez à présent vérifier dans les fichiers de configuration si elle est correcte.
## 4. Proposition de solution
Une fois le problème identifié, il faut le corriger.

Expliquez les changements effectués pour rétablir l'état attendu du système.
Validez votre résolution :
donnez les commandes à utiliser pour prouver que le bug est résolu.
montrer une preuve (screenshot) que c'est bien le cas
