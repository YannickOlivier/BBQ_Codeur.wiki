# Début du projet : réalisation d'un codeur HEVC utilisable via une interface Web

## Objectif du projet : 

* Réaliser un outil de transcodage à travers une interface web 
* Documentation simple
* Interface simple d’utilisation
* Deux modes : un mode USER FRIENDLY un mode ADVANCED 
    * USER FRIENDLY :
     * Compromis entre vitesse et qualité d’encodage
    * ADVANCED : 
     * Différents profils  
     * Possible de créer les différents profils

## Fonctions et fonctionnalités principales :
     
    * Global :
     * Gérer les logs : onglet ou page web ?
     * Serveur NODE.JS : multiplateforme
     * Push des sources sur GIT

    * Envoyer des médias au serveur
      * Drag and drop d’un fichier (plusieurs fichiers) 
       * HTTP
      * Watchfolder d’un dossier 
       * FTP : un dossier par config

    * Transcoder
     * INPUT :
      * Vérification du fichier en entrée : différentes règles (ffprobe)
      * Permet d’afficher les caractéristiques du fichier en entrée
      * Affichage de la vignette GIF
     * Traitement :
      * Différents profils d’encodage 
      * Création d’un profil en JSON (création d’un string pour ffmpeg)
      * Prise en charge du H264 dans les profils (basic) 
      * Pourcentage d’avancement 1/XX
     * OUTPUT :
      * Vérification des aspects techniques : ffprobe
      * Temps d’encodage du fichier
      * PSNR avec graphique
     * Délivrer le média :
      * Téléchargement du fichier en http
      * Téléchargement du LOT en ZIP
      * Envoi via WeTrasnfer
