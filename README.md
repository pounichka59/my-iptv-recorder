[![iptv-live-auto-recording-hta](README/logo-f.png)](https://cbilling.eu/index.php)

## interface simple et intuitive pour enregistrer vos émissions TV (IPTV, diffusion en direct), fonction d'arret d'enregistrement automatique et programmation de début d'enregistrement:

Ce script vous permet d'enregistrer vos émissions TV favorites en qualité d'image impeccable  avec un fichier de sortie MP4 relativement léger (optimisation parfaite, moins de 700Mo /H possible). Autre avantage très important: Lancez votre enregistrement et oubliez, pas besoin de surveiller vous êtes libre l'enregistrement s'arretera automartiquement.

- fonctionne avec un pack TV de Cbilling (code à adapter pour une playlist IPTV différente) 
- nécessite VLC installé sur l'ordinateur.
- fichier de sortie MP4, copier ensuite ce fichier sur une clef USB à destination du port USB de votre lecteur BlueRay de salon, ou de votre lecteur multimedia android (ex.: XiaomiTV).
- arrêt de l'enregistrement automatique après une durée modifiable librement.
- fonction de début d'entregistrement programmé, à désactiver ou réactiver à volonté selon vos besoins.

  
**objectif d'utilisation et avantages:**
- obtenir l'enregistrement d'une emission TV
- fin d'enregistrement automatique (rien à surveiller)
- programmer un début d'enregistrement
- interface simple et intuitive
- Fichier de sortie optimisé avec une qualité d'image parfaite
- aucun réglage technique, tout est automatique...  (codec, nombre d'images par secondes, définition d'image, etc...).

**Mise en place (pour cet exemple: avec un pack Cbilling):**
- cliquer sur "Download" pour télécharger les trois fichiers complémentaires **start.hta**, **tv_recorder.htm** et **channels.json** ([Télécharger le zip](https://github.com/pounichka59/my-iptv-recorder/releases/download/latest/mon-iptv-recorder.zip)), puis déposer les fichiers dans le repertoire de votre choix (exemple: dans  C:\PRG\IPTV_RECORDER\)
- créer sur le bureau un raccourcis de **start.hta**.  Manipulation simple que je propose: CTRL+C pour copier le fichier puis clic droit sur le bureau et choisir "coller le raccourcis". Ensuite double cliquer sur le raccourcis pour lancer l'interface de cet outil.
- nécessaire une premiere fois: saisir une première fois l'identifiant de votre pack et cliquer sur le bouton "modifier" afin de le conserver en mémoire.

  

[![iptv-live-auto-recording-hta](README/watching_cbilling.png)](https://cbilling.eu/index.php)


## Objectif technique / découverte au travers de cet exercice:

Cet exemple permet de créer du contenu html (fichier texte avec extension **.hta**, testé sous Windows 10 pro) exploitable sans navigateur, ... double-cliquer sur ce fichier et il ouvre une fenetre html (position, dimension au choix en parametre) sans navigateur  !  (interface épurée), pas de barre d'adresse ni le moindre menu, juste afficher ce qu'il faut, avec ou sans bordules autour, comme une vrai application à part entière, et sans installation...  PUISSANT: L'interface est capable d'agir sur toutes les fonctions de l'ordinateur     et ses applications, ce projet vous présente un exemple avec VLC: Créez et maitrisez parfaitement sans aucun outil votre propre appli personnalisée, avec une interface intégralement créée fidèlement selon votre imagination, disposant de capacités d'actions diverses diverses infinies (selon ce que votre ordinateur sait faire !), .... vous avez aussi possibilité d'écrire dans des fichiers, de les lire, d'interpretter tout contenu, de lister le contenus de répertoires etc ...  pourquoi pas créer un plan interractif de votre maison pour le pilotage de tous vos équipementss "intelligents" ....  

**idées d'évolution de ce projet:**
- modifier la destination du fichier de sortie (par exemple pour que le fichuer d'enregistrement soit déposé directement sur clef USB)
- ajouter / supprimer un programme d'enregistrement
- pilotage à distance: pour ajouter un programme d'enregistrement et l'activer
- Gestion des abonnements IPTV et des chaines (autres que Cbilling)
- Gestion des catégories
- autres évolutions...

Auteur de ce code (sans ia, donc parfaitement controlé, ordonné, propre) vous êtes libres de l'adapter selon vos besoins, sa conception permet de traiter généralement n'importe quelle liste de lecture IPTV (pas uniquement Cbilling), bonne utilisation !

  Sylvain DANGEL / [PrestAzur.fr](https://www.prestazur.fr/)
---

Revendeur de pack TV Cbilling, vous pouvez me contacter pour tout abonnement. Au besoin je livre également des terminaux pour votre téléviseur, offrant un affichage direct et en plein écran des chaines TV de votre abonnement (accès immédiatement au démarrage, sans passer par un menu, tel que celà se produit généralement sur tout lecteurs multimédia), accompagné d'une télécommande munie de touches numerotées (comme sur la télécommande d'une TV classique) permettant de zapper librement, offrant un confort d'utilisation, tout simplement, stable sans nécessité de mise à jour et autre désagrément. En résumé: branchez, allumez, visionnez.

Pour vos besoins multimedia je propose aussi des routeurs neufs pré-équipés VPN CyberGhost, vous permettant de protéger ensemble tout appareils connectés en Wi-Fi ou par cable ethernet sur ce routeur. 
Ce modèle de routeur VPN Cyberghost convient parfaitement pour le streamming ou le visionnage TV (mémoire interne, processeur performant...), il ne contient pas de systeme android embarqué donc son fonctionnement est totalement stable et constant, l'esprit libre oubliez définitivement toute notion de mise à jour perpétuelle, aucun changement n'est nécessire dans la durée.
