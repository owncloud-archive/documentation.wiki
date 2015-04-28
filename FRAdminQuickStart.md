# Guide de démarrage rapide ownCloud v7
Ce guide s'adresse aux administrateurs d'une installation ownCloud existante afin de leur permettre de maximiser l'utilisation d'une telle installation, tant pour son usage quotidien que pour les trucs et astuces utiles aux utilisateurs de leur installation.
**Note:** l'indicateur **(#)** désigne les informations s'appliquant aux administrateurs seulement.
## Description rapide d'ownCloud
ownCloud est un logiciel libre offrant une plateforme de services de stockage et partage de fichiers et d'applications diverses en ligne, comme le calendrier, le carnet d'adresses, la liste de tâches, etc. Les services offerts via ownCloud sont basés sur des protocoles libres et ouverts tel WebDAV, CalDAV et CardDAV. Pour plus d'informations, voyez https://fr.wikipedia.org/wiki/OwnCloud
## Documentation officielle
Note: La documentation officielle d'ownCloud est disponible uniquement en anglais pour l'instant.
 * User Manual: [HTML](https://doc.owncloud.org/server/7.0/user_manual/) / [PDF](https://doc.owncloud.org/server/7.0/ownCloudUserManual.pdf)
 * Administrator Manual **(#)**: [HTML](https://doc.owncloud.org/server/7.0/admin_manual/) / [PDF](https://doc.owncloud.org/server/7.0/ownCloudAdminManual.pdf)
 * ownCloud Desktop Client Manual: [HTML](https://doc.owncloud.org/desktop/1.7/) / [PDF](https://doc.owncloud.org/desktop/1.7/ownCloudClientManual.pdf)
 * Applications mobiles
  * ownCloud Android App manual [HTML](https://doc.owncloud.org/android/) / [PDF](https://doc.owncloud.org/android/ownCloudAndroidAppManual.pdf)
  * ownCloud iOS App manual [HTML](https://doc.owncloud.org/ios/) / [PDF](https://doc.owncloud.org/ios/ownCloudiOSAppManual.pdf)

## Coordonnées de votre fournisseur ownCloud
En cas d'urgence, de questions techniques, de panne ou difficultés d'utilisation ou fonctionnement, conservez ces informations à jour:

* Adresse complète du service: https://_____________________
* Fournisseur ownCloud: ________________
* Téléphone: ___________________________
* Contact technique / courriel: ____________________________
* Utilisateur(s) administrateur(s): ________________________

## Premiers pas
Lors du premier accès via l'interface web d'ownCloud il est important de vérifier ces informations:

 * **Avez-vous spécifié votre courriel?** Cette information est importante pour pouvoir récupérer le mot de passe en cas de perte, ainsi que pour les notifications.
Pour configurer l'adresse courriel de votre utilisateur, une fois identifié, allez dans **Personnel**, disponible en cliquant sur votre nom d'utilisateur (haut, droite). Trouvez la section **Adresse email**, une fois le courriel modifié un indicateur vert **Email sauvegardé** s'affichera brièvement.
 * **Lors de la création d'un utilisateur, avez-vous rappelé qu'il doit s'identifier et spećifier son courriel?** **(#)** - l'administrateur ne peut pas spécifier ou changer l'adresse courriel d'un utilisateur, c'est un e caractéristique d'ownCloud
 * **Avez-vous vérifié que les envois de courriels de notifications fonctionnent bien ?** **(#)** Pour indiquer à ownCloud quelle méthode utiliser pour l'envois des courriels de notification, la configuration se trouve sous le menu **Administration**, dans la section **Serveur mail**. Si c'est fonctionnel, lorsque vous cliquez **Envoyer un e-email** un courriel ayant pour objet ** tester les paramètres d'e-mail** devrait apparaître dans le compte courriel correspondant à votre profil ownCloud. Si ce n'est pas le cas, contactez votre fournisseur ownCloud

## Archivage automatique et récupération de fichiers (contrôle de versions)
(source: [ownCloud User Manual | Version Control](https://doc.owncloud.org/server/7.0/user_manual/files/versioncontrol.html))

ownCloud propose une gestion simple des versions des révisions de vos fichiers. Cette gestion crée des sauvegardes de fichiers qui sont accessibles via l'interface web. L'historique du fichier où permet de restaurer un fichier à une version précédente. 

Pour restaurer une version spécifique d'un fichier, placez votre curseur sur un fichier et cliquez sur le lien **Versions**. Si une version est disponible, vous devriez voir une liste.

En cliquant sur **Restaurer** vis-à-vis de toute version, le fichier correspondant remplacera la dernière version.

Les anciennes versions expirent automatiquement afin toujours garder plus de 50% de l'espace disponible consacré aux utilisateurs. Chaque fois qu'un fichier change, ses versions antérieures sont ajustées selon ces règles:

* Pour la première seconde ownCloud garde une seule version
* Pour les 10 premières secondes ownCloud garde une version toutes les 2 secondes
* Pour la première minute ownCloud garde une version toutes les 10 secondes
* Pendant la première heure ownCloud maintient une seule version chaque minute
* Pour les 24 premières heures ownCloud garde une version toutes les heures
* Pour les 30 premiers jours ownCloud garde une version tous les jours
* Après les 30 premiers jours ownCloud garde une version chaque semaine

Si les versions stockées dépassent 50% de l'espace disponible aux utilisateurs, ownCloud supprime les versions les plus anciennes jusqu'à ce qu'il respecte de nouveau la limite de l'espace disque.

**Attention:** l'archivage n'est pas l'équivalent de copies de sécurité.

## Partages de fichiers
## Partage de calendriers
## Partage de carnets d'adresses
## Partage de listes (ToDo)
