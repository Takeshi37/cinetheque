# Kinothèque

**Version 2.18.3**

**Ton suivi personnel de films, séries et jeux vidéo, dans l'esprit de Kodi (skin Arctic Fuse 3).**
Une seule app, sur ton PC et ton téléphone, synchronisée entre les deux. Gratuite, sans pub, sans abonnement, et sans compte à créer chez quelqu'un d'autre : **tes données restent chez toi**.

> Tu as reçu un lien vers l'app ? Va directement au [Démarrage](#démarrage-une-seule-fois-environ-10-minutes). Tu arrives sur une app **vide** : personne ne voit ta liste, et tu ne vois celle de personne.

![Accueil de Kinothèque](captures/01-accueil.webp)

---

## Nouveautés de la 2.18.3

- **Lanceur MPC-BE invisible** — un petit relais lance PowerShell sans aucune fenêtre : seul MPC-BE apparaît. À réinstaller une fois. Astuce : si Chrome était ouvert pendant l'installation, ferme-le complètement puis relance-le.
- **Regarder** — le bouton vert prend toute la largeur, comme les autres boutons de la fiche. Chaque version du menu est désormais un vrai lien, transmis directement par le navigateur au lanceur MPC-BE.
- **Disques de films, retouches** — sur les affiches, le badge « Disque » est remplacé par un simple symbole de disque en haut à droite. Dans la fiche, le bouton vert **Regarder** (avec le même symbole) ouvre un menu déroulant : les versions disponibles, puis « Associer un autre fichier ». Le lanceur MPC-BE est fiabilisé (appel direct de PowerShell, message en cas d'erreur, journal `lanceur.log`) : il faut le réinstaller une fois.
- **Disques de films (PC)** — dans ⚙ Paramètres › Disques de films, ajoute le dossier racine de chacun de tes disques externes (Chrome ou Edge) : Kinothèque lit tous les sous-dossiers, reconnaît les films d'après le nom des fichiers (titre français ou original + année) et affiche un badge **Disque** sur leurs affiches. Dans la fiche, **▶ Regarder** ouvre le film dans MPC-BE ; s'il existe plusieurs versions (Remux, 4KLight…), tu choisis laquelle (définition, source, HDR, audio, langue, taille, disque). Un fichier non reconnu peut être associé à la main. Le résultat du scan reste sur ton PC (jamais synchronisé ni publié).
- **Lanceur MPC-BE** — à installer une fois : bouton « ⬇ Lanceur MPC-BE », puis double-clic sur le fichier téléchargé (sans droits administrateur). Il retrouve tout seul le disque même si sa lettre change.
- **Retrait de la photo de team** ajoutée en 2.17.0 : les teams gardent uniquement leur nom, leur type et leurs couleurs.
- **Historique : regroupement des épisodes** — quand plusieurs épisodes d'une même série et d'une même saison sont vus le même jour, ils sont réunis en une seule entrée dépliable (repliée par défaut) au lieu d'empiler des lignes identiques. L'entête affiche la plage (ex. « Saison 3 · épisodes 1 à 8 ») et le nombre d'épisodes ; un clic déplie le détail de chaque épisode (toujours modifiable/supprimable), un autre clic replie. L'état plié/déplié est conservé.
- **Garde-fou « Marquer comme vu » (séries)** — cliquer « Vu » sur une série multi-saisons demande désormais une confirmation indiquant le nombre d'épisodes restants qui seront cochés (ex. « Cela cochera les 8 épisodes qu'il te reste à voir, sur 10 au total »). Un appui accidentel ne peut plus cocher toute une série d'un coup. Pas de confirmation quand il ne reste qu'un seul épisode.
- **Correctif thème Abordage (suite)** — l'assombrissement latéral gauche de la bannière (lisibilité du titre) suit lui aussi la couleur du thème : le côté gauche se fond désormais dans le fond du thème au lieu de former un bloc quasi-noir. Fondu uniforme gauche/droite/bas, sur PC et téléphone.
- **Correctif thème Abordage** — le fondu du bas de la bannière suit désormais la couleur du fond du thème : plus de cassure nette en bas de l'image dans la fiche (le dégradé était figé sur la teinte du thème par défaut).
- **Thèmes (skins) + nouveau thème « Abordage »** 🏴‍☠️ — un sélecteur de thème dans Paramètres permet de changer toute l'apparence de l'interface. Le thème **Abordage** adopte une ambiance pirate : palette bleu nuit + or cuivré, chiffres en police « registre de bord », titres dorés, et un vocabulaire d'équipage (Le Pont, À l'abordage, Les Convois, Le Sillage, Embarquer…). Le choix est synchronisé PC ↔ téléphone. Les recherches/paramètres gardent une info-bulle avec leur nom habituel.
- **Fiche : « Dossiers » renommé « Sagas »** (et « Les Convois » en thème Abordage).
- **Interface épurée** : les textes d'aide des Paramètres (clés API, synchro, mise en ligne, sauvegarde, diaporama…) sont raccourcis à une ligne ou retirés, pour alléger l'écran — surtout sur mobile.
- **Correctif fiche de visionnage** : en ouvrant un visionnage depuis l'historique (bouton ✎), la fenêtre s'affiche désormais **en haut**, menus « Détails techniques » et « Fan art » repliés — fini l'ouverture tout en bas sur le menu déroulant.
- **Nouvelle identité : Kinothèque** 🎉 — l'application change de nom (ex-« Cinéthèque ») et adopte un nouveau logo : un monogramme « K » sur fond sombre, au bleu de l'interface. Il est repris partout : en-tête, onglet du navigateur, icône d'application (PWA) et favicon.
- **Ajustements fiche** : le fan art de saison est un peu plus haut (on en voit davantage), et la marge intérieure de la fiche est symétrique à gauche et à droite (la barre de défilement ne décale plus le contenu).
- **Fiche réorganisée (surtout sur PC)** : les sections *Saisons & épisodes* et *Distribution* s'étendent désormais sur **toute la largeur** (fini le vide à gauche). Les blocs du haut sont compactés (Priorité passe sous Statut, Collection sous Ma note). *Dossiers* et *Historique de visionnage* sont repliés dans des menus déroulants, et les tags des lignes d'historique sont alignés de façon régulière. L'onglet du navigateur s'appelle maintenant « Cinéthèque ».
- **Cadrage du fan art de saison** : le fan art affiché quand tu déplies une saison était parfois trop rogné (têtes coupées), surtout sur PC. Désormais il est cadré un peu plus haut par défaut, et tu peux l'ajuster toi-même : ouvre une saison, clique **✎ Fan art**, puis règle le curseur **« Cadrage ↕ »** (Haut ↔ Bas) — l'image se recadre en direct. Un bouton **Auto** revient au cadrage par défaut. Réglable saison par saison.
- **Jaquette par saison (Planning)** : dans le Planning, chaque visionnage prévu d'une série affiche la jaquette de **sa** saison (saison 2 → jaquette de la saison 2), au lieu d'une seule jaquette pour toute la série. C'est automatique (jaquette TMDB de la saison) et modifiable : dans la fiche, ouvre une saison puis **✎ Jaquette**. Les autres onglets (Accueil, À voir, Tous, Saga) gardent la jaquette générale.
- **Jaquette de la fiche** : tu peux choisir, juste pour la fiche ouverte, une affiche **sans texte** (le logo est déjà affiché en haut), via « 🖼 Modifier les images » → onglet **Jaquette de la fiche**. Les grilles (Accueil, À voir, En cours, Tous, Saga…) gardent ta jaquette principale avec son logo. Par défaut, la fiche reprend la jaquette principale : rien ne change tant que tu ne choisis pas une affiche sobre.
- **Fan art par visionnage** : dans la fenêtre de visionnage, tu choisis le fan art de ce visionnage précis. Si tu as préparé un diaporama, ses images sont proposées d'abord ; sinon tu peux charger tout le lot d'images TMDB et prendre celle que tu veux. L'historique affiche la vignette choisie.
- **Fan art par saison** : chaque saison d'une série reçoit automatiquement son propre fan art (une image de la saison), modifiable d'un clic. De quoi distinguer les saisons d'un coup d'œil.
- **Bannière mieux cadrée sur téléphone** : la bannière de la fiche est désormais rognée un peu en haut *et* un peu en bas (sa partie centrale) au lieu du haut seulement, pour un rendu plus équilibré.
- **Réglages privés** : certains réglages personnels des détails techniques restent dans tes données privées (synchronisées avec ton téléphone), avec leur éditeur dans ⚙ Paramètres.
- **La bonne piste audio** : quand la fiche MediaInfo contient plusieurs pistes, l'app prend le débit de celle qui correspond à tes boutons Son (codec, canaux, Atmos/DTS:X) et Langue (VF, VO…). La liste des pistes s'affiche pour corriger d'un clic.
- **Import MediaInfo** : importe une fiche MediaInfo (.nfo ou .txt, en glissant le fichier ou en collant le texte) et l'app remplit les détails techniques : codec, débits et taille. Les supports (qualité, son, langue) restent à choisir toi-même.
- **Diaporama de fanarts** : coche autant de fanarts que tu veux pour un film, une série, un jeu ou une Saga. Ils défilent en fondu sur l'Accueil et dans la fiche, au rythme choisi (30 secondes par défaut, de 10 secondes à 10 minutes).
- **Jaquettes et logos des jeux avec SteamGridDB** : avec une clé gratuite, chaque jeu reçoit automatiquement une jaquette verticale et un logo, et l'éditeur d'images propose toutes les jaquettes, fanarts et logos de SteamGridDB.
- **Planning toujours à jour** : un film ou un épisode marqué vu depuis n'importe où (Accueil, fiche, Historique…) quitte aussi le planning. Plus de faux « En retard » ni de faux revisionnage.
- **Bloc d'épisodes** : prévois plusieurs épisodes le même soir en une seule entrée (« S02E09 → E11 »). « C'est vu » les coche tous d'un coup.
- **« Décaler la suite »** : un épisode en retard se reporte à aujourd'hui en un clic, et tous les épisodes prévus ensuite suivent. En changeant la date d'un épisode, une case permet aussi de décaler ceux d'après.
- **Planning des séries épisode par épisode** : tu peux prévoir plusieurs épisodes d'une même série, chacun à sa date (S02E09 demain, S02E10 après-demain…). L'épisode suivant et le jour suivant sont proposés automatiquement, et un épisode coché vu quitte tout seul le planning.
- **Synchro plus sûre** : un appareil resté longtemps sans être ouvert ne peut plus écraser les modifications faites sur l'autre. À l'ouverture, il récupère d'abord la version en ligne.
- **« Récupérer des données perdues »** (⚙ Paramètres → Synchronisation) : retrouve dans les anciennes versions de ta synchro les steelbooks, plannings et détails techniques disparus, et te propose de les remettre.
- **Séries : détails techniques par saison** : les débits et le codec notés sur un seul épisode s'appliquent tout seuls aux autres épisodes de la même saison, déjà vus ou cochés ensuite. Une correction suit sur toute la saison ; un épisode où tu as mis d'autres valeurs n'est pas modifié.
- **Codecs x265 et x264** ajoutés à côté de HEVC et AVC, pour noter l'encodeur vidéo utilisé.
- **Saisie plus simple** : « 58,2 » ou « 58200 » donnent tous les deux « 58,2 Mb/s », et la taille du fichier s'affiche avec son unité (Go pour un film ; pour un épisode, Mo à partir de 100, Go en dessous).
- **Planning** : un nouvel onglet pour planifier tes prochains visionnages, en liste (par mois et par jour) ou en calendrier. Bouton « C'est vu » en un clic, titres en retard signalés, rangée « Prochainement » sur l'accueil, et les sorties de tes films « À voir » affichées à leur date.
- **Onglet « Saga »** : l'ancien onglet « Dossiers » change de nom, s'affiche bien mieux sur téléphone, et propose beaucoup plus de fanarts (dont des fanarts sans texte, choisis par défaut).
- **Steelbook** : indique sur la fiche les titres que tu as en steelbook (4K, Blu-ray ou DVD). Une pastille argentée « STEELBOOK » apparaît à côté du statut.
- **Équipe technique** : le directeur de la photo, le compositeur et le créateur (pour les séries) s'affichent sur la fiche.
- **Débits audio et vidéo** : une section « Détails techniques » (facultative) dans la fenêtre de visionnage, au format MediaInfo, consultable avec le bouton ⓘ.
- **Plateformes** : ajout de **Jellyfin** et **Emby** ; Apple TV+ devient **Apple TV** et Max devient **HBO Max**, comme les services officiels.
- **Numéro de visionnage automatique** : « 2ᵉ visionnage », « 3ᵉ visionnage »… au-dessus du titre dans l'historique.
- Et depuis la dernière version du guide : catégorie **Lecteur**, formats cumulables (**IMAX, Open Matte, DCP, 3D**), bouton **HDR**, badges son fusionnés (**« TrueHD 7.1 Atmos »**, **« DTS:X 7.1 »**), **Bravia Core**, **Movies Anywhere**, **Kodi**, et un affichage téléphone entièrement revu (vertical et horizontal).

Le détail de chaque version est dans l'[Historique des versions](#historique-des-versions).

---

## Sommaire

- [Ce que fait l'application](#ce-que-fait-lapplication)
- [Démarrage (une seule fois)](#démarrage-une-seule-fois-environ-10-minutes)
- [Installer l'app sur ton téléphone et ton PC](#installer-lapp-sur-ton-téléphone-et-ton-pc)
- [Au quotidien](#au-quotidien)
- [Raccourcis clavier](#raccourcis-clavier)
- [Tes données : confidentialité et sauvegarde](#tes-données--confidentialité-et-sauvegarde)
- [Problèmes fréquents](#problèmes-fréquents)
- [Crédits](#crédits)
- [Historique des versions](#historique-des-versions)

---

## Ce que fait l'application

### Accueil
- Un grand **fanart** plein écran change au survol de chaque titre, avec son **logo**, l'année, la durée, les genres, la classification, la **note TMDB** et le résumé. Des boutons permettent d'ouvrir la fiche, de marquer comme vu ou de lancer la bande-annonce.
- Des rangées de jaquettes :
  - **En cours** ;
  - **Prochainement** : tes 5 prochains visionnages planifiés ;
  - **Ma file d'attente**, numérotée ;
  - **Saga** ;
  - **Ajoutés récemment** ;
  - tes **genres** les plus présents ;
  - **Pour une soirée courte** (1 h 40 maximum) ;
  - **Vus récemment**.
- Des statistiques en un coup d'œil : nombre de titres à voir, temps de film restant, nombre de vus, vus ce mois-ci.
- Le bouton **« Au hasard »** (le dé) tire un film de ta liste « À voir » quand tu n'arrives pas à choisir.

![Rangées de l'accueil](captures/02-accueil-rangees.webp)
*Les rangées de l'accueil : en cours, prochainement (le planning), ta file d'attente numérotée…*

![Sagas et genres sur l'accueil](captures/02b-accueil-sagas.webp)
*… puis tes sagas, les ajouts récents et une rangée par genre.*

### Ajouter des films et des séries
- Il y a trois façons d'ajouter un titre :
  - **un code IMDb** (comme tt0137523), **un code TMDB** (comme 550), ou un lien IMDb ou TMDB copié depuis ton navigateur ;
  - **l'import en masse** : tu colles une liste, un titre par ligne, et tout est ajouté d'un coup. L'ordre de la liste devient ta file d'attente.
  - **la recherche par titre**.
- Les jaquettes, fanarts, logos, le résumé (en français), le casting, la bande-annonce, la durée et la note sont récupérés automatiquement.
- Tu peux ajouter un titre en « À voir » ou en « Déjà vu », et le ranger directement dans un dossier.

![Liste des films vus](captures/03-liste.webp)
*Une liste (ici « Vus ») : recherche, genres, tri, dossiers, films ou séries, jaquettes ou fanarts.*

### La fiche d'un titre
- La fiche affiche une bannière avec le logo, le résumé, le réalisateur (ou le créateur pour une série), le **directeur de la photo**, le **compositeur**, la date de sortie, la durée, le pays et la note.
- Le **casting** est présenté avec les photos des acteurs, et des liens mènent à la **bande-annonce**, à IMDb et à TMDB.
- Pour chaque titre, tu peux :
  - choisir un statut (**À voir**, **En cours** ou **Vu**) et la date du visionnage ;
  - lui donner **ta note** (de 1 à 5 étoiles) ;
  - le **mettre en tête de file** ;
  - le **planifier** à une date précise (bouton « Planifier » sous la jaquette) ;
  - indiquer que tu l'as en **Steelbook**, avec son format (4K, Blu-ray ou DVD) : une pastille argentée « STEELBOOK 4K » s'affiche alors à côté du statut ;
  - écrire des **notes perso** (version à regarder, qui te l'a conseillé…).
- Les fiches ajoutées avant la 2.0.0 récupèrent toutes seules le directeur de la photo et le compositeur à leur première ouverture.

![Fiche d'un film](captures/04-fiche-film.webp)
*La fiche d'un film : logo, résumé, réalisation, directeur de la photo, musique, statut, note, steelbook.*

![Fiche d'une série](captures/04b-fiche-serie.webp)
*La fiche d'une série : création, musique, épisodes vus, et le bouton du planning (« Prévu aujourd'hui · S02E09 »).*

### Séries : saison par saison, épisode par épisode
- Chaque saison peut se déplier. Tu y trouves la liste des épisodes avec leur image, leur titre, leur date et leur résumé, et une case à cocher pour chacun.
- Le bouton **« Saison vue »** coche une saison entière d'un coup.
- Le bouton **« Vu jusqu'ici »** coche un épisode et tous ceux d'avant, saisons précédentes comprises. C'est pratique si tu reprends une série en cours de route.
- Une barre de progression indique où tu en es, avec le **prochain épisode à voir** et la date du prochain épisode diffusé.
- Le statut change tout seul :
  - la série passe en « En cours » dès le premier épisode coché ;
  - elle passe en « Vu » quand tu es à jour ;
  - elle repasse en « En cours » quand de nouveaux épisodes sortent.
- Sur l'accueil, le bouton **« Marquer S02E05 vu »** te permet d'avancer sans ouvrir la fiche.

![Saisons et épisodes](captures/13-episodes.webp)
*Les saisons et épisodes d'une série : progression, prochain épisode, « Saison vue », image et résumé de chaque épisode.*

### Saga
- L'onglet **Saga** regroupe tes sagas officielles et tes dossiers perso.
- Le bouton **« Importer une saga »** fonctionne pour les sagas officielles : James Bond, Harry Potter, Le Seigneur des anneaux, etc. Tous les films déjà sortis sont ajoutés, dans l'ordre de sortie.
- Tu peux aussi créer des **dossiers manuels** pour tout le reste : Marvel, DC, un réalisateur, un thème… Un même film peut se trouver dans plusieurs dossiers.
- Les sagas affichent automatiquement leur **logo** et un **fanart sans texte** (pour éviter un logo en double sur la carte). Les deux se changent dans « Images… », qui propose les images de la saga dans toutes les langues **et** les meilleurs fanarts de chacun de ses films.
- Sur téléphone, les cartes prennent toute la largeur (une par ligne à la verticale, deux ou trois à l'horizontale).
- Les films d'un dossier sont **numérotés**. Tu peux les trier dans ton ordre perso (en faisant glisser les jaquettes), par date de sortie ou par titre.
- Chaque dossier affiche sa progression (films vus sur le total), le temps restant et un bouton **« Prochain »**.

![Sagas et dossiers](captures/06-sagas.webp)
*Les sagas et dossiers, avec leur logo et leur progression.*

### Planning
- L'onglet **Planning** liste tes prochains visionnages, regroupés par mois puis par jour, avec de grandes jaquettes et un repère « Aujourd'hui », « Demain » ou « Dans 5 jours ».
- Un bouton bascule en **calendrier** du mois : une mini-jaquette dans chaque jour planifié, et des flèches pour changer de mois. Clique sur un jour vide pour y planifier un titre.
- Pour planifier : bouton **« Planifier »** dans l'onglet ou sur la fiche. Tu choisis la date, et si tu veux l'heure (une liste pour les heures, une pour les minutes), le support prévu et, pour une série, l'épisode.
- Pour une **série**, chaque clic sur « Planifier » ajoute un nouvel épisode au planning sans toucher aux précédents : l'app propose le prochain épisode ni vu ni déjà prévu, et le lendemain du dernier jour planifié. Tu peux tout changer avant d'enregistrer.
- **Bloc d'épisodes** : à côté de l'épisode, choisis « × 2 épisodes », « × 3 épisodes »… pour en prévoir plusieurs à la suite le même jour. Le bloc s'affiche « S02E09 → E11 », passe à la saison suivante si besoin, et se raccourcit tout seul si tu coches certains épisodes avant les autres.
- **Décaler** : sous un épisode en retard, le bouton **« Décaler la suite »** le reporte à aujourd'hui et décale du même nombre de jours tous les épisodes prévus après lui. Quand tu modifies la date d'un épisode, la case **« Décaler aussi les épisodes prévus ensuite »** (cochée par défaut) fait la même chose.
- Sur chaque jaquette :
  - **✓ C'est vu** ouvre la fenêtre de visionnage déjà remplie (date et support), et le titre quitte le planning à l'enregistrement ; pour un épisode, il est directement coché vu ;
  - **✎** modifie la date ;
  - **✕** retire ce visionnage du planning.
- Un épisode coché vu depuis la fiche de la série quitte aussi le planning tout seul. De même, un film marqué vu depuis l'Accueil, sa fiche ou l'Historique quitte le planning (s'il était prévu au plus tard deux jours après la date du visionnage ; un revisionnage prévu plus loin reste en place).
- Un titre dont la date est passée sans avoir été vu apparaît dans **« En retard »**, en orange.
- Les films « À voir » qui ne sont **pas encore sortis** apparaissent automatiquement à leur date de sortie TMDB, avec un contour en pointillés.

![Planning en liste](captures/11-planning-liste.webp)
*Le planning en liste : par mois et par jour, avec l'heure, l'épisode et le support prévus.*

![Planning en calendrier](captures/12-planning-calendrier.webp)
*Le planning en calendrier : une mini-jaquette par visionnage prévu, les sorties en pointillés.*

### Historique de visionnage
- Quand tu marques un film comme vu, une petite fenêtre te demande :
  - **la date** ;
  - **la plateforme** : Netflix, Prime Video, Disney+, Canal+, Apple TV, HBO Max, Paramount+, Bravia Core, Movies Anywhere, Blu-ray 4K, Kodi, Plex, Jellyfin, Emby, Cinéma… ;
  - **le lecteur** : Shield, Ugoos, Zidoo, Dune HD, Apple TV, Fire TV Stick, Chromecast / Google TV, Xbox, PlayStation, lecteur Blu-ray 4K… ;
  - **la qualité** : SD, 720p, 1080p, 1080p HDR10, 4K, 4K HDR10, 4K HDR10+, 4K Dolby Vision, HDR. **IMAX, Open Matte, DCP et 3D** se cumulent avec la qualité (un clic les active, un autre les retire) ;
  - **l'écran** : TV, vidéoprojecteur, IMAX, Dolby Cinema, 4DX, 3D… (au cinéma, la source « Cinéma » suffit pour une salle classique) ;
  - **le son**, composé comme sur une fiche technique : codec (DDP, TrueHD, DTS-HD MA, LPCM…), canaux (2.0, 5.1, 7.1), son immersif (Dolby Atmos ou DTS:X) et source de la piste (LD, VHS, CD-ROM). Ça donne par exemple « DDP 5.1 Atmos » ou « DTS:X 7.1 » ;
  - **la langue** : VF, VO, VOSTFR ;
  - en option, les **détails techniques** (section repliée) : débit vidéo, débit audio (avec des raccourcis 448, 640, 768, 1 024 et 1 509 kb/s), codec vidéo (HEVC, AVC, x265, x264, AV1, VC-1, MPEG-2) et taille du fichier. Tu tapes juste le nombre, en kb/s ou en Mb/s : « 58,3 » et « 58300 » donnent tous les deux « 58,3 Mb/s ». L'unité s'affiche comme dans MediaInfo, en kb/s jusqu'à 10 000 puis en Mb/s. La taille se tape aussi sans unité : pour un film, c'est en Go (« 61,7 » → « 61,7 Go », « 120 » → « 120 Go ») ; pour un épisode, un nombre à partir de 100 est en Mo (« 850 » → « 850 Mo »), en dessous en Go (« 2,3 » → « 2,3 Go »), et 1 000 Mo ou plus s'affichent en Go (« 1500 » → « 1,5 Go »). Une lettre après le nombre force l'unité (« 850m », « 2g », « 1,2t »), et l'aperçu sous la case montre ce qui a été compris. Pour une série, les débits et le codec notés sur un épisode s'appliquent tout seuls aux autres épisodes de la même saison, déjà vus ou cochés ensuite (la taille reste propre à chaque épisode). Un épisode où tu as mis d'autres valeurs n'est pas modifié.
  - dans ces mêmes détails : le **nom du fichier** et quelques **étiquettes perso**, gérées dans ⚙ Paramètres et rangées dans tes données privées (synchronisées avec ton téléphone, jamais dans l'app publiée).
  - **Importer une fiche MediaInfo** : bouton « Importer », glisser-déposer du fichier sur PC, ou « Coller » pour coller le texte de MediaInfo (anglais ou français). L'app lit le nom du fichier, le codec vidéo (x265/x264 repérés dans la bibliothèque d'encodage), les débits vidéo et audio et la taille. Les boutons de supports (qualité d'image, son, langue…) ne sont pas touchés : tu les choisis toujours toi-même. Tu vérifies, puis tu enregistres.
  - **plusieurs pistes audio** : l'app lit toutes les pistes de la fiche et prend le débit de celle qui correspond à tes boutons **Son** (codec, canaux, Atmos ou DTS:X) et **Langue** (VF → piste française ; VO → piste originale ; une langue perso « VFQ » → piste canadienne). Si tu changes un bouton ensuite, la piste suit. La liste « Piste audio regardée » (par exemple « VF · TrueHD 7.1 Atmos · 3 090 kb/s ») permet de corriger d'un clic. Elle sert seulement à choisir le débit et n'est pas enregistrée. Le fichier est lu sur ton appareil, rien n'est envoyé.
  - pour une série, ces réglages suivent eux aussi toute la saison.

  Chaque liste a un bouton « + Autre » pour ajouter tes propres choix. La fenêtre est **pré-remplie avec ton dernier support**.
- Les épisodes de séries sont enregistrés automatiquement, sans fenêtre.
- La page Historique affiche :
  - une **frise** par mois et par jour, avec des badges colorés, toujours dans le même ordre (DCP, qualité, IMAX, Open Matte, 3D). Les noms longs sont abrégés sur les cartes : « MA » pour Movies Anywhere, « Max » pour HBO Max, « OM » pour Open Matte ;
  - au-dessus du titre, la pastille violette **« 2ᵉ visionnage »**, « 3ᵉ visionnage »… calculée automatiquement d'après tes dates ;
  - le bouton **ⓘ** (à côté du crayon et de la corbeille) quand tu as noté des détails techniques : un clic les affiche, un autre les masque ;
  - des **statistiques** : visionnages, temps total, support favori ;
  - un **calendrier de l'année** qui montre tes jours de visionnage ;
  - la répartition par support, écran et lecteur ;
  - des filtres et une recherche.
- Tu peux aussi **ajouter un visionnage passé** à la main. La case « Re-visionnage » sert à signaler un film déjà vu avant de l'ajouter à l'app.

![Historique](captures/07-historique.webp)
*L'historique : statistiques, calendrier de l'année, supports et frise des visionnages.*

![Fenêtre de visionnage](captures/08-visionnage.webp)
*La fenêtre de visionnage : date, source, qualité, écran, son et langue.*

### Jeux vidéo
- Les jeux s'ajoutent par une recherche dans une base de plus de 500 000 jeux (RAWG), ou manuellement.
- Chaque jeu a un statut : **À jouer**, **En cours**, **Terminé**, **100 %** ou **Abandonné**. Les dates de début et de fin se remplissent toutes seules.
- Tu peux noter ta plateforme, ton **temps de jeu**, ta note et des notes perso.
- La fiche du jeu affiche la note Metacritic, le studio, les plateformes, la durée moyenne et les **captures d'écran**. Chaque capture peut servir de fanart en un clic.
- Avec une clé **SteamGridDB** (facultative), chaque jeu reçoit tout seul une **jaquette verticale** et un **logo**, y compris les jeux déjà dans ta liste. Dans « Modifier les images », tu choisis parmi toutes les jaquettes, fanarts (« heroes ») et logos de SteamGridDB, sans les images animées ni les visuels humoristiques. Un choix personnel n'est jamais remplacé.

![Jeux vidéo](captures/09-jeux-video.webp)
*L'onglet jeux vidéo : à jouer, en cours, terminés, temps de jeu.*

### Personnaliser toutes les images (comme sur Jellyfin)
- Pour **chaque film, série, jeu ou dossier**, tu peux changer la **jaquette**, le **fanart (bannière)** et le **logo**.
- Tu peux choisir parmi toutes les images TMDB (toutes langues, avec un filtre « Sans texte ») ou SteamGridDB pour les jeux, **coller l'adresse d'une image** (fanart.tv, SteamGridDB, Google Images…) ou **importer une image depuis ton PC**.
- Tes choix sont conservés même après une mise à jour des fiches. Le bouton « Rétablir par défaut » revient à l'image d'origine.
- **Diaporama** : dans l'onglet Fanart, le petit **＋** en haut à gauche de chaque image l'ajoute au diaporama (sans limite de nombre). Les fanarts choisis sont numérotés, le fanart principal compris, et défilent en fondu sur l'Accueil et en haut de la fiche. Le rythme (30 secondes par défaut) se choisit directement dans la ligne « Diaporama » de l'éditeur, ou dans **⚙ Paramètres → Défilement des fanarts** : 10, 20, 30 ou 45 secondes, 1, 2, 5 ou 10 minutes, ou jamais. Le fondu entre deux fanarts dure un peu plus de 2 secondes. « Retirer le diaporama » enlève tous les fanarts du diaporama de ce titre (le fanart principal reste). Le défilement se met en pause quand l'app n'est pas affichée, et ne demande quasiment rien à l'appareil.

![Éditeur d'images](captures/05-editeur-images.webp)
*L'éditeur d'images : toutes les jaquettes, fanarts et logos, filtrables par langue, et le diaporama (fanarts numérotés, rythme réglable).*

### Une vraie app, synchronisée
- Tu l'installes sur ton **téléphone** et ton **PC** avec une icône, et elle s'ouvre en plein écran.
- La **synchronisation est automatique**. Le petit nuage en haut indique son état :
  - vert : tout est synchronisé ;
  - orange : un envoi est en attente ;
  - rouge : il y a un problème.
- Les images déjà vues sont gardées en mémoire, et l'app s'ouvre même sans connexion.

![Sur téléphone](captures/14-telephone.webp)
*Sur téléphone : accueil, historique, planning en liste et en calendrier, fiche d'un film.*

---

## Démarrage (une seule fois, environ 10 minutes)

### Étape 1 : ouvrir l'app
Ouvre le lien qu'on t'a envoyé :
- dans **Chrome** sur PC et sur Android ;
- dans **Safari** sur iPhone.

Au premier lancement, les **Paramètres** (la roue crantée ⚙) s'ouvrent tout seuls.

### Étape 2 : la clé TMDB (obligatoire, gratuite)
C'est elle qui donne accès aux jaquettes, aux résumés et aux fiches des films et des séries.
1. Crée un compte sur **[themoviedb.org](https://www.themoviedb.org/signup)** et valide ton adresse e-mail.
2. Va dans **[Paramètres → API](https://www.themoviedb.org/settings/api)**, puis clique sur « Créer » ou « Demander une clé d'API ». Choisis **« Developer »** et accepte les conditions.
3. Remplis le petit formulaire. Indique un usage personnel ; pour le site, tu peux mettre l'adresse de l'app.
4. Copie la **« Clé d'API (v3) »** ou le **« Jeton d'accès en lecture (v4) »**. Les deux fonctionnent.
5. Dans l'app, va dans **⚙ Paramètres**, colle la clé, clique sur **Tester**, puis sur **Enregistrer**.

### Étape 3 : la clé RAWG (facultatif, pour les jeux vidéo)
1. Va sur **[rawg.io/apidocs](https://rawg.io/apidocs)** et clique sur **« Get API key »**. Crée un compte et remplis le formulaire (usage personnel).
2. Copie la clé, puis colle-la dans **⚙ Paramètres → Clé API RAWG** et clique sur **Enregistrer**.

Sans cette clé, tu peux quand même ajouter des jeux à la main.

### Étape 3 bis : la clé SteamGridDB (facultatif, pour les jaquettes et logos des jeux)
1. Connecte-toi sur **[steamgriddb.com](https://www.steamgriddb.com)** avec ton compte Steam.
2. Ouvre **[steamgriddb.com/profile/preferences/api](https://www.steamgriddb.com/profile/preferences/api)** et clique sur **« Generate API key »**.
3. Colle la clé dans **⚙ Paramètres → Clé API SteamGridDB**, clique sur **Tester**, puis **Enregistrer**. Les jaquettes et logos de tes jeux arrivent dans la foulée.

Si le test répond que SteamGridDB bloque les appels depuis le navigateur, il faut un petit relais gratuit (voir « Problèmes fréquents »).

### Étape 4 : la synchronisation PC ↔ téléphone (facultatif, mais conseillé)
Tes données sont gardées dans ton propre compte GitHub, gratuit, dans un espace secret.
1. Crée un compte sur **[github.com](https://github.com/signup)** si tu n'en as pas.
2. Dans l'app, va dans **⚙ Paramètres → Synchronisation PC ↔ téléphone** et clique sur le lien **« Crée ta clé d'accès »**. GitHub s'ouvre avec les bonnes cases déjà cochées.
   - Pour **Expiration**, choisis **« No expiration »**.
   - Clique sur **« Generate token »** en bas de la page.
   - **Copie tout de suite la clé** (elle commence par ghp_). GitHub ne l'affiche qu'une seule fois.
3. Reviens dans l'app, colle la clé, puis clique sur **« Connecter »**. Le nuage en haut passe au vert.

> Le bouton « Créer ma propre copie sur mon GitHub » ne sert pas pour utiliser l'app. Il te donne ta propre adresse, indépendante de celle qu'on t'a envoyée (voir [Problèmes fréquents](#problèmes-fréquents)).

![Paramètres](captures/10-parametres.webp)
*Les paramètres : clés API (masquées), synchronisation GitHub, récupération des données et application en ligne.*

---

## Installer l'app sur ton téléphone et ton PC

Commence par faire les étapes 1 à 4 sur ton **PC**.

### Android
1. Sur le PC, va dans **⚙ Paramètres → Synchronisation**, clique sur **« QR code pour mon téléphone »** et laisse l'onglet **« Android / PC »**.
2. **Scanne le code** avec l'appareil photo du téléphone. L'app s'ouvre **déjà connectée**, avec toute ta liste et tes clés.
3. Dans le menu **⋮** de Chrome, choisis **« Ajouter à l'écran d'accueil »** ou **« Installer l'application »**.

### iPhone
Sur iPhone, l'app installée sur l'écran d'accueil ne partage pas les données de Safari. Il faut donc la connecter **depuis l'icône** :
1. Ouvre le lien de l'app dans **Safari**, touche **Partager** (le carré avec une flèche), puis **« Sur l'écran d'accueil »**.
2. **Ouvre l'app depuis sa nouvelle icône.**
3. Sur le PC, va dans **⚙ Paramètres → Synchronisation → « QR code pour mon téléphone »** et choisis l'onglet **« iPhone (clé seule) »**.
4. Scanne le code avec l'appareil photo, puis touche le texte qui apparaît pour le **copier**.
5. Dans l'app, va dans **⚙ Paramètres → Synchronisation**, colle la clé, puis clique sur **« Connecter »**. Toute ta liste arrive.

### PC (Windows ou Mac)
Ouvre le lien de l'app dans **Chrome** ou **Edge**, puis clique sur l'icône **« Installer »** dans la barre d'adresse (un petit écran avec une flèche). L'app a alors sa propre fenêtre et son icône dans le menu Démarrer.

> ⚠️ **Ne partage jamais ton QR code ni ta clé GitHub** : ils donnent accès à tes données.

---

## Au quotidien

| Tu veux… | Comment faire |
|---|---|
| Ajouter un film ou une série | Bouton **+ Ajouter** (ou touche A), puis colle un code IMDb ou TMDB, un lien, une liste, ou cherche par titre |
| Marquer un film comme vu | Bouton **« Marquer comme vu »** (sur l'accueil ou dans la fiche), puis indique le support et la date |
| Avancer dans une série | Bouton **« Marquer S01E04 vu »** sur l'accueil, ou coche les épisodes dans la fiche |
| Ranger un film dans un dossier | Dans sa fiche, section **Dossiers** : clique sur le dossier voulu, ou sur « + Nouveau dossier » |
| Importer une saga complète | Dans la fiche d'un film de la saga, clique sur **« Importer la saga »**, ou va dans l'onglet Saga puis « Importer » |
| Planifier un visionnage | Bouton **« Planifier »** dans la fiche, ou onglet **Planning** → « Planifier » (ou clic sur un jour du calendrier) |
| Indiquer un steelbook | Dans la fiche, bloc Statut → **Collection** → « Steelbook », puis le format |
| Changer une jaquette, un fanart ou un logo | Dans la fiche, clique sur la jaquette ou sur **« Modifier les images »** |
| Corriger le support d'un visionnage | Dans l'onglet **Historique**, survole la ligne puis clique sur le crayon ✎ |
| Ne pas savoir quoi regarder | Bouton **dé** (ou touche R) |
| Forcer la synchronisation | **⚙ Paramètres → Synchronisation → « Synchroniser maintenant »** |
| Retrouver des données disparues | **⚙ Paramètres → Synchronisation → « Récupérer des données perdues »** |

Tu peux modifier ta liste sur le PC puis ouvrir l'app sur le téléphone : elle se met à jour toute seule en quelques secondes. Si tu as modifié les deux appareils sans connexion, c'est la version la plus récente qui est gardée, sans question. Les changements faits automatiquement à l'ouverture de l'app (mise à jour des fiches, conversions après une nouvelle version) ne comptent pas comme des modifications : un appareil resté fermé longtemps reprend toujours d'abord la version en ligne.

---

## Raccourcis clavier

| Touche | Action |
|---|---|
| ← → ↑ ↓ | Se déplacer entre les jaquettes, comme dans Kodi |
| Entrée | Ouvrir la fiche |
| Échap | Fermer la fenêtre ouverte |
| A | Ajouter un film, une série ou un jeu |
| R | Tirer au hasard dans la liste « À voir » |
| / | Aller à la recherche |
| Suppr | Retirer un film du dossier (dans un dossier) |

---

## Tes données : confidentialité et sauvegarde

- **Tout reste chez toi.** Ta liste, ton historique, tes jeux et tes clés sont enregistrés dans ton navigateur et dans ton propre GitHub (si tu actives la synchro). **Personne d'autre n'y a accès, pas même la personne qui t'a envoyé le lien.** L'app en ligne ne contient que du code.
- La synchro utilise un **gist secret** dans ton compte GitHub. Il n'est pas listé publiquement et n'est accessible qu'avec son adresse exacte, qui n'apparaît nulle part.
- **Fais une sauvegarde de temps en temps.** Va dans **⚙ Paramètres → Exporter (.json)** : le fichier contient toute ta liste, tes dossiers, ton historique et tes jeux. Tu peux le réimporter avec « Importer (.json) ».
- Les images que tu **importes depuis ton PC** prennent de la place dans le navigateur, qui est limitée à quelques Mo. Quand c'est possible, préfère coller l'adresse d'une image.

---

## Problèmes fréquents

**Les jaquettes ne s'affichent pas, ou le message « Clé API TMDB manquante » apparaît**
Ta clé TMDB n'est pas renseignée ou elle est mal copiée. Va dans ⚙ Paramètres, recolle la clé, puis clique sur **Tester**.

**Le message « Clé GitHub invalide ou expirée » apparaît**
Ta clé a été supprimée ou a expiré. Recrée-la (étape 4), puis va dans ⚙ Paramètres → Synchronisation, clique sur « Déconnecter cet appareil » et reconnecte-toi avec la nouvelle clé.

**Le nuage est rouge**
Tu es probablement hors connexion. La synchro reprend toute seule dès que le réseau revient. Tu peux aussi cliquer sur « Synchroniser maintenant ».

**Des steelbooks, plannings ou détails techniques ont disparu**
Va dans ⚙ Paramètres → Synchronisation → **« Récupérer des données perdues »**. L'app relit les versions des 14 derniers jours, t'indique ce qu'elle a retrouvé et le remet si tu confirmes.

**Je ne vois pas mes données sur le téléphone**
Vérifie que le téléphone est bien connecté : ⚙ Paramètres → Synchronisation doit afficher « Synchro active ». Sur iPhone, la connexion doit se faire **dans l'app ouverte depuis son icône**, pas dans Safari.

**Les descriptions des jeux sont en anglais**
C'est normal : la base RAWG est surtout en anglais. Les films et les séries, eux, sont en français.

**Il n'y a pas de jaquette verticale ni de logo pour un jeu**
RAWG n'en fournit pas : renseigne une clé SteamGridDB (Étape 3 bis), ils arriveront tout seuls. Sans clé, va sur **[steamgriddb.com](https://www.steamgriddb.com)**, cherche le jeu, fais un clic droit sur l'image (onglets Grids ou Logos), « Copier l'adresse de l'image », puis colle-la dans « Modifier les images ».

**SteamGridDB « bloque les appels depuis le navigateur »**
Certains sites refusent d'être appelés directement depuis une page web. Un relais gratuit sur Cloudflare règle ça en 5 minutes :
1. Crée un compte sur **[dash.cloudflare.com](https://dash.cloudflare.com)**, puis **Workers & Pages → Create → Create Worker**. Donne-lui un nom et clique sur **Deploy**.
2. Clique sur **Edit code**, remplace tout par le code ci-dessous, puis **Deploy**.
3. Copie l'adresse du worker (`https://….workers.dev`) dans **⚙ Paramètres → Clé API SteamGridDB → Relais**, puis **Tester**.

```js
export default {
  async fetch(req) {
    const cors = { 'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Headers': 'Authorization', 'Access-Control-Allow-Methods': 'GET, OPTIONS' };
    if (req.method === 'OPTIONS') return new Response(null, { headers: cors });
    if (req.method !== 'GET') return new Response('GET uniquement', { status: 405, headers: cors });
    const u = new URL(req.url);
    const r = await fetch('https://www.steamgriddb.com/api/v2' + u.pathname + u.search, { headers: { Authorization: req.headers.get('Authorization') || '' } });
    const h = new Headers(r.headers); Object.entries(cors).forEach(([k, v]) => h.set(k, v));
    return new Response(r.body, { status: r.status, headers: h });
  }
};
```
Le relais ne stocke rien : il transmet seulement ta demande à SteamGridDB, avec ta clé, et renvoie la réponse.

**Une nouvelle version de l'app est sortie, mais je vois l'ancienne**
Ferme l'app et rouvre-la, ou recharge la page. Elle se met à jour toute seule dès que la version en ligne change. Le numéro de version est affiché en haut des ⚙ Paramètres.

**Je veux ma propre copie, indépendante du lien qu'on m'a donné**
Ta clé GitHub doit avoir la case « public_repo » cochée. Va dans ⚙ Paramètres → Synchronisation et clique sur **« Créer ma propre copie sur mon GitHub »**. Ton app sera disponible à l'adresse **https://tonpseudo.github.io/cinetheque/** au bout d'une à deux minutes. Tes données restent les mêmes : elles sont dans ton GitHub.

---

## Crédits

- Les données des films et des séries viennent de **[TMDB](https://www.themoviedb.org)**. *Ce produit utilise l'API TMDB mais n'est ni approuvé ni certifié par TMDB.*
- Les données des jeux vidéo viennent de **[RAWG](https://rawg.io)**, leurs jaquettes et logos de **[SteamGridDB](https://www.steamgriddb.com)**.
- La génération des QR codes utilise **qrcode-generator** de Kazuhiko Arase (licence MIT).
- La police est **Inter**.
- Le design est inspiré du skin **Arctic Fuse 3** pour Kodi.

---

## Historique des versions

Les numéros suivent la convention **MAJEUR.MINEUR.CORRECTIF** : une nouveauté fait monter le deuxième chiffre, une correction le troisième, et un gros changement le premier.

| Version | Contenu |
|---|---|
| **2.18.3** | Lanceur MPC-BE sans fenêtre PowerShell visible |
| **2.18.2** | Bouton « Regarder » pleine largeur, versions en liens directs vers le lanceur |
| **2.18.1** | Symbole de disque discret sur les affiches, menu déroulant « Regarder », lanceur MPC-BE fiabilisé |
| **2.18.0** | Disques de films : scan de disques externes, badge « Disque », ▶ Regarder dans MPC-BE avec choix de la version, lanceur à installer |
| **2.17.1** | Retrait de la photo de team |
| **2.17.0** | Photo de team (retirée en 2.17.1) |
| **2.16.0** | Historique : épisodes d'une même série/saison vus le même jour regroupés en une entrée dépliable (plage « S3 · ép. 1 à 8 ») |
| **2.15.3** | Garde-fou : confirmation avant de marquer une série multi-saisons entièrement vue (évite les cochages accidentels) |
| **2.15.2** | Correctif : assombrissement gauche de la bannière adapté au thème (fondu uniforme en Abordage) |
| **2.15.1** | Correctif : fondu de bannière de la fiche adapté à la couleur du thème (Abordage) |
| **2.15.0** | Système de thèmes + thème pirate « Abordage » (palette, polices, vocabulaire d'équipage), sélecteur dans Paramètres, synchronisé ; « Dossiers » renommé « Sagas » dans la fiche |
| **2.14.2** | Textes d'aide des Paramètres raccourcis (une ligne) ou retirés, pour une interface plus épurée |
| **2.14.1** | Correctif : la fiche de visionnage s'ouvre en haut (menus techniques/fan art repliés) au lieu d'être scrollée tout en bas |
| **2.14.0** | Nouvelle identité « Kinothèque » : nom et logo (monogramme K) repris dans l'en-tête, l'onglet, l'icône PWA et le favicon |
| **2.13.1** | Fan art de saison plus haut + marge intérieure de la fiche symétrique (barre de défilement) |
| **2.13.0** | Fiche réorganisée : Saisons & Distribution en pleine largeur, blocs du haut compactés, Dossiers et Historique repliables, tags d'historique alignés |
| **2.12.0** | Cadrage vertical réglable du fan art de saison (curseur « Cadrage ↕ » dans ✎ Fan art), cadrage par défaut un peu plus haut |
| **2.11.0** | Jaquette par saison dans le Planning : chaque épisode prévu affiche la jaquette de sa saison (auto TMDB, modifiable via ✎ Jaquette dans la fiche) |
| **2.10.0** | Jaquette propre à la fiche du film : une affiche sans texte sur la fiche, sans toucher aux jaquettes des grilles (onglet « Jaquette de la fiche » dans Modifier les images) |
| **2.9.0** | Fan art par visionnage (choisi dans l'historique), fan art par saison (automatique, modifiable), et bannière de la fiche mieux cadrée sur téléphone (rognée haut *et* bas) |
| **2.8.5** | Vues Saga : fondu du bas allégé pour ne plus laisser de zone noire quand il y a peu de films |
| 2.8.4 | Synchro des réglages privés fiabilisée : les listes de tes deux appareils sont fusionnées, un appareil vide n'efface plus l'autre |
| 2.8.3 | Nouvelles captures d'écran (PC et téléphone) et bouton « Envoyer des captures » ; les réglages privés passent aussi au téléphone quand un ancien appareil les avait oubliés |
| 2.8.2 | Textes du guide simplifiés ; détails techniques plus sobres pour un nouvel utilisateur |
| 2.8.1 | Correction de l'import d'un fichier de réglages depuis « Sauvegarde → Importer » |
| 2.8.0 | Réglages privés des détails techniques, avec leur éditeur dans les paramètres |
| 2.7.1 | Boutons plus sobres dans les détails techniques |
| 2.7.0 | Fiche MediaInfo à plusieurs pistes audio : débit de la piste qui correspond aux boutons Son et Langue, liste des pistes pour corriger |
| 2.6.2 | Petite correction de couleurs |
| 2.6.1 | L'import MediaInfo ne remplit plus que les détails techniques ; diaporama à 30 s par défaut, réglable dans l'éditeur d'images, fondu plus lent |
| 2.6.0 | Import d'une fiche MediaInfo dans les détails techniques |
| 2.5.0 | Diaporama de fanarts en fondu (films, séries, jeux, Sagas), rythme réglable |
| 2.4.0 | Jaquettes, fanarts et logos des jeux avec SteamGridDB (automatiques et au choix) ; un visionnage noté depuis n'importe où retire le planning correspondant ; bouton « Prévu… » de la fiche sur deux lignes ; mentions TMDB et raccourcis affichés seulement sur l'Accueil, textes d'aide retirés des pages |
| 2.3.0 | Planning : bloc de plusieurs épisodes le même jour, bouton « Décaler la suite » et décalage des épisodes suivants |
| 2.2.0 | Planning : plusieurs épisodes prévus par série, épisode et jour suivants proposés, heure en listes déroulantes, pointillés des sorties corrigés sur téléphone |
| 2.1.3 | Boutons de synchronisation rangés sur deux colonnes |
| 2.1.2 | Synchro corrigée (un appareil ancien n'écrase plus l'autre à l'ouverture) et bouton « Récupérer des données perdues » |
| 2.1.1 | Taille du fichier : Mo ou Go deviné selon film ou épisode, conversion automatique en Go |
| 2.1.0 | Séries : débits et codec appliqués automatiquement à toute la saison ; codecs x265 et x264 |
| 2.0.3 | Retrait du cadre « Équipe technique » dans l'Historique (le directeur de la photo et le compositeur restent sur la fiche) |
| 2.0.2 | Débit tapé en Mb/s reconnu (« 58,2 » → 58,2 Mb/s), taille du fichier affichée en Go |
| 2.0.1 | Bouton ⓘ redessiné : même taille que le crayon et la corbeille |
| **2.0.0** | Onglet Planning (liste, calendrier, « C'est vu », retards, sorties), onglet Saga (renommé, affichage téléphone, fanarts élargis et sans texte), Steelbook, directeur de la photo et compositeur, débits audio/vidéo avec bouton ⓘ, Jellyfin et Emby, Apple TV et HBO Max, numéro de version dans les Paramètres |
| 1.8.1 | Logo de la bannière à la même taille dans tous les onglets sur téléphone |
| 1.8.0 | Numéro de visionnage automatique (« 2ᵉ visionnage »…) |
| 1.7.0 | Kodi (au lieu de « Fichier / Kodi »), Open Matte |
| 1.6.1 à 1.6.4 | Téléphone : liste des épisodes, textes et boutons plus compacts, onglets en mode paysage, section Son |
| 1.6.0 | Badge « DTS:X 7.1 » fusionné, Movies Anywhere |
| 1.5.0 | Badge « TrueHD 7.1 Atmos » fusionné |
| 1.4.0 / 1.4.1 | Bravia Core ; liseré du badge Dolby Vision retiré |
| 1.3.0 à 1.3.2 | DCP et 3D cumulables, bouton HDR, ordre fixe des badges, DTS:X avant les canaux |
| 1.2.0 | IMAX cumulable avec la qualité |
| 1.1.0 à 1.1.2 | Catégorie Lecteur, Shield, couleur HDR10+, correction des bords des badges |
| 1.0.0 | Première version complète : bibliothèque, séries, sagas, historique, images, jeux, synchronisation, application en ligne |

