### Objectif du projet : 

* Réaliser un outil de transcodage à travers une interface web 
* Documentation simple
* Interface simple d’utilisation
* Deux modes : un mode USER FRIENDLY un mode ADVANCED 
* * USER FRIENDLY :
* * * *Compromis entre vitesse et qualité d’encodage
* * ADVANCED : 
* * * Différents réglages 


Fonctions et fonctionnalités principales :
-	Global :
o	Gérer les logs : onglet ou page web ?
o	Serveur NODE.JS : multiplateforme
o	Push des sources sur GIT

-	Envoyer des médias au serveur
o	Drag and drop d’un fichier (plusieurs fichiers)
	HTTP
o	Watchfolder d’un dossier 
	FTP : un dossier par config
-	Transcoder
o	INPUT :
	Vérification du fichier en entrée : différentes règles (ffprobe)
	Permet d’afficher les caractéristiques du fichier en entrée
	Affichage de la vignette GIF
o	Traitement :
	Différents profils d’encodage 
•	Création d’un profil en JSON (création d’un string pour ffmpeg)
•	Prise en charge du H264 dans les profils (basic) 
	Pourcentage d’avancement 1/XX
o	OUTPUT :
	Vérification des aspects techniques : ffprobe
	Temps d’encodage du fichier
	PSNR avec graphique
-	Délivrer le média :
	Téléchargement du fichier en http
	Téléchargement du LOT en ZIP
	Envoi via WeTrasnfer
