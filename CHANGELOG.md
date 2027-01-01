# Nouveautés

Notes de version affichées par l'application avec chaque mise à jour, puis consultables après l'installation (PC : Réglages → Application ; Android : section Mises à jour).

Règles (vérifiées par la CI, `.github/scripts/changelog.py check`) :

- une section `## X.Y.Z — AAAA-MM-JJ` par version publiée, la plus récente en haut ; la version du Cargo.toml racine doit avoir la sienne ;
- une ligne `- ` par changement, en mots d'utilisateur (texte simple : la mise en forme n'est pas affichée) ;
- `[PC]` ou `[Android]` en tête d'un changement propre à une plateforme ; sans préfixe, il est montré sur les deux.

## 0.51.0 — 2027-01-02

- [PC] Dans Réunions, choisissez le format SRT ou WebVTT pour exporter les sous-titres sans retranscrire l’audio.

## 0.50.1 — 2026-12-14

- Fin des mots inventés en fin de dictée (« Merci. », « Yeah. », « Thank you. ») : le bruit qui suit la dernière phrase (toucher de l'écran pour arrêter, souffle, déclic) et le silence final ne sont plus transcrits.
- [Android] Plus d'espace ajoutée au début d'un champ vide, notamment dans les pages web et les messageries ; pas d'espace non plus après une apostrophe ou une parenthèse ouvrante.

## 0.50.0 — 2026-11-28

- Vocabulaire universel et corrections phonétiques / floues : votre dictionnaire personnel s'applique désormais directement après la transcription (dictées, insertion au fil de la dictée et réunions) afin que Parakeet, Vosk et le mode sans LLM (ainsi que les styles en texte brut) profitent de la même précision sur les noms propres, sigles et jargon, avec garde contre les faux positifs sur les mots courants.
- Corrections explicites « entendu → écrit » : dans Dictionnaire (PC et Android), ajoutez des remplacements précis pour les mots ou expressions que la transcription déforme toujours (ex. « poste graisse » → « PostgreSQL »), appliqués à chaud, exportés avec les réglages et synchronisés sur le Wi-Fi local entre vos appareils.

## 0.49.0 — 2026-11-28

- Mode traduction : la liste passe de 6 à 35 langues courantes (japonais, chinois, coréen, arabe, polonais, ukrainien, russe, suédois, turc, grec, hindi…) ; sur PC, l'option « Autre langue… » permet en plus de saisir librement n'importe quelle langue ou code ISO.
- [PC] Pack de traduction local téléchargeable (M2M100, licence MIT, ~640 Mo, 100 langues) dans Réglages → Dictée et traduction : traduisez vos dictées 100 % hors-ligne et sans coût LLM (vérifié par SHA-256, partage ONNX Runtime avec Parakeet et les intervenants, supprimable en deux clics), avec choix du moteur (Automatique, Pack local hors-ligne ou LLM uniquement).

## 0.48.0 — 2026-11-28

- [PC] En fenêtre maximisée, toutes les pages (Accueil, Réunions et rapport complet, Historique, Dictionnaire, Snippets, Styles, Prompts et Réglages) utilisent désormais toute la largeur disponible à l'écran.
- [PC] Détection d'une application par clic : cliquez sur « Détecter par clic » dans Réglages → Dictée et traduction (applications exclues du contexte d'écran) ou sur « Détecter » dans Styles par application, puis cliquez sur la fenêtre voulue (ou choisissez-la dans la barre des tâches / Alt+Tab) pour ajouter automatiquement son exécutable sans avoir à le chercher (Échap annule).

## 0.47.0 — 2026-11-27

- Prétraitement audio local du micro avant transcription (activé par défaut ; réglable dans PC : Réglages → Reconnaissance locale, Android : Réglages → Dictée) : filtre passe-haut 80 Hz qui élimine bruits sourds, bourdonnement secteur et décalage continu avant la détection de silence (moins d'hallucinations), et normalisation douce du niveau pour mieux comprendre les micros faibles ou éloignés sans amplifier le silence ni écrêter les pics.

## 0.46.1 — 2026-11-27

- [PC] Correction de la dictée dans les réglages sous Windows : la touche de dictée est de nouveau détectée lorsque la fenêtre de VoiceToText a le focus, ce qui rétablit la zone de test des réglages.
- [PC] Correction de l'erreur 404 au téléchargement d'ONNX Runtime (utilisé par la reconnaissance des intervenants, Parakeet et la recherche sémantique locale) : les bibliothèques officielles de Microsoft sont désormais téléchargées depuis PyPI (toujours vérifiées par taille et empreinte SHA-256).

## 0.46.0 — 2026-11-26

- [PC] Détection automatique de la fin d'une réunion : dès que l'application d'appel (Teams, Zoom, Discord, navigateur…) libère le micro, un court délai de grâce s'affiche dans la pastille (« Réunion 12:34 · fin 15 s ») pour tolérer une reconnexion ou un changement de micro, puis l'enregistrement s'arrête tout seul et lance la fin de la transcription et le compte rendu (activé par défaut ; réglable dans Réglages → Réunions, ne s'applique pas aux conférences).
- [PC] Option d'arrêt après silence prolongé (2 à 15 min, désactivée par défaut) pour les réunions en présentiel démarrées à la main, et fermeture automatique de la fenêtre « Appel détecté » si l'appel se termine avant votre réponse.

## 0.45.0 — 2026-11-26

- [PC] Floutage rapide de zones sensibles en capture commentée : pendant que vous tenez le raccourci pour dessiner, faites un clic gauche glissé pour masquer une zone (clés API, adresses mail, données personnelles) sur toutes les images capturées ; clic droit pour annuler la dernière zone.
- [PC] Nouvelle option « Vérifier et flouter les images avant collage ou envoi au LLM » (Réglages → Capture commentée) et entrée « Flouter la dernière capture commentée… » dans le menu de l'icône : tracez des rectangles sur la planche (Flou fort, Pixelliser ou Bandeau noir) avant le collage et avant tout envoi d'images au LLM vision.

## 0.44.0 — 2026-11-26

- [PC] Recherche sémantique locale (opt-in dans Réglages → Réunions) : un modèle multilingue léger exécuté sur votre PC (ONNX Runtime, rien n'est envoyé) retrouve vos passages de réunions et de rapports même avec des synonymes ou d'autres formulations, en combinant mots-clés exacts et proximité de sens.
- [PC] Sélection des passages améliorée pour « Poser une question » (RAG hybride) : classement par pertinence sur toutes les réunions et leurs rapports complets, meilleure diversité entre réunions, prise en charge des sigles courts et recherche par le sens lorsqu'elle est activée.

## 0.43.0 — 2026-11-25

- [PC] Onglet « Rapport complet » dans la page Réunions (parité Android) : faites rédiger par l'IA un rapport interactif structuré (synthèse, points clés, chapitres horodatés, accords, désaccords, risques, chiffres et plan d'action) avec sommaire, recherche interne, filtres, cases d'actions persistantes, réécoute audio et export en fichier HTML autonome ou copie Markdown.
- [PC] La recherche globale de la page Réunions explore désormais aussi les rapports complets et ouvre directement l'onglet Rapport sur le passage trouvé.
- [PC] Nouvelle section « Consignes de style du rapport complet » dans la page Prompts pour ajuster le ton et le niveau de détail du rapport sans casser son format JSON fixe.

## 0.42.0 — 2026-11-25

- [PC] Le presse-papier est désormais restauré en entier après une dictée ou un Command Mode, et plus seulement le texte brut : les images, le texte mis en forme (HTML, RTF) et les fichiers copiés restent intacts sur Windows comme sur Linux (X11 et Wayland).
- [PC] Lors de dictées successives rapides ou de l'insertion au fil de la dictée, le contenu d'origine du presse-papier est conservé jusqu'à la fin sans jamais écraser ce que vous copiez entre-temps.

## 0.41.0 — 2026-11-21

- Nouvelle option « Insérer le texte au fil de la dictée » (désactivée par défaut) : pendant une longue dictée, chaque phrase est nettoyée puis insérée dès que vous marquez une pause, au lieu de tout insérer à la fin. Vous voyez ce qui est écrit et pouvez vous reprendre ; « annule la dernière dictée » efface la dernière phrase insérée.
- [PC] Les derniers mots reconnus s'affichent aussi dans la pastille quand vous maintenez la touche de dictée, plus seulement en mains libres. L'option d'insertion au fil de la dictée (Réglages → Dictée et traduction) s'applique en mains libres ; en maintenant la touche, le texte est collé au relâchement.
- [Android] Les derniers mots reconnus s'affichent aussi quand vous maintenez le micro du clavier. L'option d'insertion au fil de la dictée (Réglages → Dictée) fonctionne avec le clavier, en maintenant le micro comme en mains libres, et avec la bulle ; jamais sur un mot de passe.

## 0.40.0 — 2026-11-20

- Carnet de voix local (opt-in, 100 % local et chiffré) : mémorisez la voix des intervenants habituels uniquement à votre demande pour qu'ils soient reconnus automatiquement d'une réunion à l'autre, en complément de la détection des présentations (« je m'appelle… »). Aucune empreinte vocale ne quitte votre appareil et chaque voix peut être oubliée en un clic.
- [PC] Bouton « Mémoriser / Enrichir la voix de … » dans la fiche des réunions, indication de confiance sur les voix reconnues et gestion complète (renommage, oubli en un clic, effacement global) dans Réglages → Réunions → Carnet de voix local.
- [Android] Bouton « Mémoriser / Enrichir la voix de … » dans la fenêtre Intervenants d'une réunion, reconnaissance automatique à la fin de l'analyse vocale et gestion du Carnet de voix local depuis l'écran Réunions (et la recherche des réglages).

## 0.39.0 — 2026-11-19

- Prévisualisation en continu pendant la dictée mains libres : la reconnaissance vocale découpe désormais les longues dictées aux pauses au fil de la parole pour afficher les derniers mots reconnus en direct, puis exécute un seul nettoyage IA cohérent et une seule insertion à l'arrêt.
- [PC] Aperçu en direct dans la pastille flottante (et dans la zone de test des réglages) en mode mains libres, avec conservation de l'audio complet pour « Réessayer » et annulation immédiate par Échap.
- [Android] Aperçu en direct dans la barre d'état du clavier lors d'une dictée mains libres (appui court sur le micro) ; strictement désactivé sur les champs de mot de passe et sans historique en navigation privée.

## 0.38.0 — 2026-11-19

- Synchronisation Wi-Fi : appairage direct sans scanner de QR code. Ouvrez Réglages → Synchronisation sur le PC et sur le téléphone, cliquez directement sur l'appareil détecté sur le réseau local, vérifiez que le code à 6 chiffres affiché sur les deux écrans est identique, puis validez des deux côtés.
- [PC] Bouton Appairer sur chaque appareil détecté en Wi-Fi et carte de confirmation du code à 6 chiffres (acceptation ouverte uniquement tant que la page Synchronisation est affichée).
- [Android] Le téléphone s'annonce temporairement sur le Wi-Fi tant que l'écran Synchronisation Wi-Fi est ouvert : vous pouvez lancer l'appairage par code à 6 chiffres depuis le PC comme depuis le téléphone.

## 0.37.0 — 2026-11-19

- Contexte du champ actif (option désactivée par défaut) : lit quelques mots autour du curseur pour mieux orthographier les noms propres, sigles et termes techniques lors de la reconnaissance vocale et du nettoyage IA. Jamais lu sur les mots de passe, la navigation privée ni les gestionnaires de mots de passe ; les secrets éventuels sont écartés localement et rien n'est enregistré dans l'historique ni les journaux.
- [PC] Lecture du champ actif sous Windows via UI Automation, activable dans Réglages → Dictée et traduction avec liste d'applications exclues.
- [Android] Lecture du contexte autour du curseur depuis le clavier et la bulle de dictée, activable dans Réglages → Dictée avec liste d'applications exclues.

## 0.36.0 — 2026-11-19

- Synchronisation locale Wi-Fi entre PC, Steam Deck et Android, chiffrée de bout en bout et sans cloud ni compte : dictionnaire, snippets, styles, prompts, profils LLM et réunions sont fusionnés sur votre réseau local. Les clés API ne quittent jamais leur appareil.
- [PC] Nouvelle section Réglages → Synchronisation : écoute locale activée à la demande (ou automatiquement dès qu'un appareil est appairé), QR code d'appairage à usage unique avec empreinte de vérification, copie de lien entre PC, découverte automatique mDNS, synchro en un clic et secours manuel IP:port.
- [Android] Nouvelle section Synchronisation Wi-Fi : scannez le QR code du PC avec l'appareil photo du téléphone (ou collez le lien), découvrez vos PC sur le Wi-Fi et synchronisez réglages et réunions en un appui, avec secours manuel IP:port.

## 0.35.1 — 2026-11-18

- [Android] Le bouton « Toutes les réunions » de l'écran d'accueil s'affiche en entier, à la même hauteur que « Enregistrer ».

## 0.35.0 — 2026-11-18

- [Android] Rapport complet d'une réunion, rédigé par l'IA quand vous le demandez (onglet Rapport) : synthèse, points clés, chapitres avec leur passage de transcription, analyse (accords, désaccords, risques, chiffres, questions ouvertes) et plan d'action (qui, quoi, échéance, priorité).
- [Android] Dans le rapport : sommaire, recherche sans tenir compte des majuscules ni des accents, filtres (décisions, actions, citations…), et chaque élément renvoie au moment où il a été dit, avec ▶ pour le réécouter. Les actions se cochent au fur et à mesure.
- [Android] Rapport enregistré en un fichier HTML qui s'ouvre dans n'importe quel navigateur, avec le sommaire et la recherche, ou partagé en texte. Les longs enregistrements sont analysés partie par partie ; le compte rendu habituel ne change pas.

## 0.34.0 — 2026-11-17

- [Android] Choix du micro dans Réglages → Dictée : micro du téléphone, casque filaire, micro USB ou casque Bluetooth. Un micro branché apparaît aussitôt dans la liste ; débranché, Android reprend son micro en attendant. Le choix vaut pour la dictée et les réunions.
- [Android] Savoir quel micro enregistre : « Tester le micro » montre le niveau de la voix et le micro qui la capte ; le micro du dernier enregistrement est indiqué dans les réglages, et celui d'une réunion sur l'écran d'enregistrement.

## 0.33.4 — 2026-11-16

- Nettoyage par l'IA plus fidèle : il retire les hésitations et corrige la ponctuation sans reformuler, résumer ni couper une partie de la phrase. Le changement se voit surtout sur Android, où la transcription brute est moins propre et poussait l'IA à trop réécrire. Les prompts personnalisés ne changent pas.

## 0.33.3 — 2026-11-14

- [PC] Steam Deck : outil de diagnostic du mode Jeu, pour préparer la dictée dans le chat des jeux et le chat Steam. Il n'enregistre rien au micro et n'envoie rien ; procédure dans le guide (README, « Mode Jeu du Steam Deck »).

## 0.33.2 — 2026-11-14

- [Android] Mise à jour : le premier appui sur « Télécharger et installer » n'échoue plus sur les Xiaomi (« Permission denied ») ; quand le téléphone refuse l'installation sans confirmation, Android la demande aussitôt.

## 0.33.1 — 2026-11-14

- Épeler un mot : les lettres écrites en toutes lettres par la transcription (« ku » pour Q, « bé », « erre »…) sont reconnues. Marquez une courte pause entre les lettres, surtout Q puis U, qui sont souvent entendus comme un seul U.
- [PC] Linux : la capture commentée fonctionne, y compris sous Wayland (KDE demande l'autorisation la première fois).
- [PC] Linux : les styles par application reconnaissent aussi les applications Wayland (Firefox, Dolphin…) sous KDE.
- [PC] Linux (Wayland) : nouvelle option dans Réglages → Raccourcis, « Déclarer les touches au bureau », pour dicter partout sans le réglage de KDE des anciennes applications X11.

## 0.33.0 — 2026-11-14

- Épeler un mot : dites ses lettres distinctement (« A, Q, U, A, D, R, O, X ») et il est écrit d'un bloc : « aquadrox ». Pratique pour un nom, un pseudo ou un mot que la transcription ne connaît pas. Fonctionne avec les commandes vocales activées.
- [PC] Steam Deck : Parakeet est le modèle de transcription choisi au premier lancement, plus léger et plus rapide sur le Deck.
- [PC] Linux : la musique et les vidéos se mettent en pause pendant la dictée, puis reprennent (Spotify, navigateurs, VLC…).
- [PC] Linux : les appels (Discord, Zoom, Slack, Signal, navigateur…) sont détectés, avec la proposition d'enregistrer la réunion, comme sur Windows.

## 0.32.0 — 2026-11-14

- [PC] VoiceToText fonctionne sous Linux, Steam Deck compris (mode Bureau) : un seul fichier AppImage à télécharger depuis la page des versions, à rendre exécutable puis à lancer, sans rien installer. Sessions X11 et Wayland (KDE) ; sous Wayland, un réglage de KDE rappelé dans Réglages → Raccourcis permet à la touche de dictée de marcher partout.
- [PC] Touches et raccourcis détectés : dans Réglages → Raccourcis, cliquez sur « Détecter » puis appuyez sur la touche ou la combinaison voulue (par exemple Alt+Maj+V), même si elle n'est pas dans la liste.
- [PC] Mode sombre : les listes déroulantes des réglages sont de nouveau lisibles.
- [PC] Steam Deck : une gâchette arrière peut servir de touche de dictée. Dans Steam, associez-la à une touche du clavier, puis « Détecter » dans VoiceToText et appuyez sur la gâchette : maintenir la gâchette dicte, la relâcher colle le texte.
- [PC] Linux : si l'application se ferme toute seule, la cause est notée dans les journaux (~/.local/share/VoiceToText/logs/).
- [PC] Linux : la pastille disparaît bien après chaque dictée.
- [PC] Sous Linux, les clés API sont rangées dans le trousseau de la session (KWallet, GNOME Keyring), Whisper utilise la carte graphique, et les mises à jour s'installent comme sur Windows, signées.
- [PC] Pas encore sous Linux : la capture commentée, la pause de la musique pendant la dictée et la détection des appels.
- [PC] Styles par application : un style prévu pour « slack.exe » s'applique aussi à Slack sous Linux, et inversement.

## 0.31.0 — 2026-11-14

- Réunions : un intervenant qui se présente est nommé tout seul. « Bonjour, je m'appelle Marie », « Moi c'est Paul », « Karim à l'appareil » : « Intervenant 2 » devient Marie dans la transcription, la copie, l'export et le compte rendu. Il faut avoir activé « Distinguer les intervenants » ; les noms apparaissent à la fin de l'enregistrement, avec les intervenants.
- Réunions : dans la liste des intervenants, la phrase où chacun s'est présenté est affichée sous son nom, pour vérifier. Corrigez ou effacez le nom s'il est faux : votre choix passe toujours devant. Tout se fait sur l'appareil, sans LLM.
- Réunions déjà enregistrées : pour chercher les présentations, changez le nombre d'intervenants puis revenez à « Selon les voix ».

## 0.30.0 — 2026-11-14

- [Android] Réglages repensés : l'accueil n'est plus une longue page. Les réglages sont rangés en catégories (Dictée, Nettoyage du texte, Dictionnaire et snippets, Bulle de dictée, Historique, Mises à jour, Aide), les plus utilisées en premier, chacune avec son état actuel en un coup d'œil (modèle prêt, fournisseur, clé manquante, nouvelle version…).
- [Android] Recherche dans les réglages : tapez « clé », « traduction » ou « taille » ; le résultat ouvre la bonne page et montre le réglage.
- [Android] En haut de l'accueil, seulement ce qui demande votre attention : nouvelle version, bulle arrêtée par le téléphone, et la mise en route tant qu'il manque quelque chose pour dicter.
- [Android] Les interrupteurs et les choix s'enregistrent dès qu'on les touche, avec une confirmation qui dit ce que cela change. Seul le fournisseur du LLM (adresse, modèle et clé, à tester ensemble) garde un bouton « Enregistrer » ; en quittant la page sans l'avoir fait, l'application demande quoi faire.
- [Android] Libellés plus courts, avec une explication sous chaque réglage. Nettoyage du texte : l'adresse et le modèle passent dans « Adresse et modèle (avancé) », ouvert d'office pour un serveur à vous.

## 0.29.0 — 2026-11-14

- [Android] Clés API par fournisseur, comme sur PC : une clé par fournisseur (DeepSeek, GLM, OpenAI, Mistral, OpenRouter…). Changer de fournisseur ne fait plus perdre la clé du précédent, et la clé d'un fournisseur n'est jamais envoyée à un autre.
- [Android] Nouvelle carte « Clés API » : la liste des clés enregistrées, avec le fournisseur qui les utilise ; « Remplacer » ou « Supprimer » (après confirmation). Les clés ne sont jamais affichées, ni en entier ni en partie.
- [Android] Nettoyage du texte : menu « Fournisseur » qui remplit l'adresse et le modèle, avec une aide pour chaque fournisseur ; il suit aussi l'adresse saisie à la main. Sous le champ de la clé, on voit tout de suite si une clé est déjà enregistrée pour cette adresse.
- [Android] « Tester ces réglages » (carte Nettoyage du texte) : essaie l'adresse, le modèle et la clé saisis avant de les enregistrer, sur une phrase d'exemple ; affiche la réponse, le temps, les jetons et le coût, ou l'erreur avec des pistes pour la corriger (clé refusée, adresse ou modèle inexact…). Les modèles proposés par le serveur s'affichent : un appui pour en choisir un.
- [Android] « Tester » sur chaque clé de la carte Clés API : vérifie qu'une clé enregistrée est toujours acceptée par son fournisseur.
- [Android] En changeant de fournisseur, les réglages propres à l'ancien (délai, tarif, paramètre « réflexion » de DeepSeek et GLM) ne sont plus envoyés au nouveau.

## 0.28.0 — 2026-11-14

- [Android] Réunions : enregistrez une réunion, un cours ou une conférence avec le téléphone posé sur la table, puis obtenez la transcription et un compte rendu par le LLM choisi. Carte « Réunions » sur l'accueil, ou appui long sur l'icône → « Enregistrer une réunion ».
- [Android] Réunions : importez un enregistrement existant (mémo vocal, note vocale, enregistrement d'appel du téléphone, cours, vidéo…), avec le bouton « Importer » ou depuis une autre application : Partager → VoiceToText.
- [Android] Réunions : l'enregistrement continue écran éteint ; grand chrono lisible de loin, « Marquer un moment » pour retrouver un passage important, arrêt depuis l'écran ou la notification.
- [Android] Réunions : la transcription se fait à la fin, sur le téléphone, avec le modèle de la dictée ; une notification prévient quand le compte rendu est prêt. Vous pouvez continuer à dicter pendant ce temps.
- [Android] Réunions : compte rendu et transcription dans deux onglets, à partager ou copier ; réécoute d'une phrase quand l'audio est gardé ; renommer, changer de type de compte rendu (réunion ou cours), refaire le compte rendu, supprimer.
- [Android] Réunions : « Distinguer les intervenants » sépare les voix (« Intervenant 1, 2… ») à la fin, sur le téléphone ; donnez-leur un nom (avec leur temps de parole, leur première phrase et ▶ pour écouter leur voix), imposez leur nombre si deux voix sont confondues. Aussi après coup, depuis le menu ⋯, quand l'audio est gardé. Deux petits modèles (33 Mo) se téléchargent la première fois.
- [Android] Réunions : l'audio est gardé sur le téléphone par défaut (stockage privé, chiffré par Android) ; au choix, effacé après la transcription ou gardé en mémoire seulement.

## 0.27.1 — 2026-11-13

- [PC] Réunions : fini les intervenants en trop. Une même voix n'est plus comptée plusieurs fois (quelques mots, un rire, un changement de ton suffisaient à créer un « Intervenant » de plus, d'autant plus souvent que la réunion était longue).
- [PC] Réunions : « Nombre d'intervenants » imposé plus juste. Les voix principales sont gardées ; avant, quelques secondes atypiques pouvaient prendre la place d'une vraie voix.
- [PC] Réunions déjà enregistrées : pour refaire le calcul, dans le bloc Intervenants, choisissez un nombre puis revenez à « Selon les voix » (ou gardez le bon nombre).

## 0.27.0 — 2026-11-11

- [PC] Le menu principal se replie en une colonne d'icônes (nom de la page au survol) : automatiquement dans les Réglages, qui ont leur propre menu, pour laisser plus de place aux réglages. Le bouton « Réduire le menu » / « Déplier le menu », en bas du menu, change ce choix ; il est retenu d'une fois sur l'autre.

## 0.26.1 — 2026-11-10

- [Android] Bulle arrêtée par le téléphone (elle disparaît et ne revient pas, même après être passé par le clavier VoiceToText) : le clavier et l'application le signalent et ouvrent directement son réglage. Il suffit de la désactiver puis de la réactiver, sans forcer l'arrêt de l'application.
- [Android] Bulle : le modèle de transcription est libéré de la mémoire une minute après l'extinction de l'écran, puis rechargé dès que la bulle réapparaît, pour que le téléphone ait moins de raisons d'arrêter l'application.
- [Android] Bulle : la cause de son dernier arrêt, donnée par Android, reste affichée dans la carte « Bulle de dictée », même après l'avoir relancée.
- [Android] Bulle : conseils complétés pour Xiaomi, Samsung… (verrouiller VoiceToText dans les applications récentes) ; sur Xiaomi, un bouton de la carte « Bulle de dictée » ouvre le réglage « Démarrage automatique », absent des informations de l'application.

## 0.26.0 — 2026-11-10

- [Android] Prompts système modifiables : dans la carte « Nettoyage du texte (LLM) », bouton « Prompts système » pour lire le prompt intégré, en créer une copie à votre goût (nettoyage et Command Mode) et choisir celui qui est utilisé ; les prompts importés du PC y apparaissent.
- [Android] Les champs de texte sur plusieurs lignes (zone d'essai, texte d'un snippet) ont retrouvé leur hauteur.

## 0.25.0 — 2026-11-09

- [Android] Bulle : un double appui passe au clavier VoiceToText (Android 11 et plus) ; sa touche clavier ramène ensuite à votre clavier habituel.

## 0.24.1 — 2026-11-09

- [Android] Clavier : Espace et Entrée ne passent plus sous la barre de navigation d'Android (boutons retour, accueil, applications) ; le clavier s'arrête au-dessus.

## 0.24.0 — 2026-11-09

- [Android] Nouvelle apparence aux couleurs du logo : en-tête avec le logo, réglages rangés en cartes, mode sombre soigné.
- [Android] Carte « Mise en route » : chaque étape (micro, modèle, clavier, bulle) est cochée une fois faite, avec le bouton qui ouvre le bon écran d'Android.
- [Android] « Enregistrer les réglages » reste visible en bas de l'écran ; les explications longues sont repliées sous « En savoir plus ».
- [Android] Clavier : vraies icônes à la place des émojis, touches arrondies, et un disque autour du micro qui suit le niveau de la voix.
- [Android] Bulle : icônes dessinées (micro, consigne, attente, terminé).
- [Android] Historique en liste, dictionnaire en pastilles, logo dans les notifications.

## 0.23.0 — 2026-11-09

- Nouveau logo : des barres de voix qui se terminent par un curseur de texte (icône de l'application).
- [PC] Nouvelle apparence : couleurs tirées du logo (encre, papier, vermillon), icônes dans les menus à la place des émojis, accueil et historique plus aérés, mode sombre retouché.
- [PC] Accueil : la barre d'aujourd'hui ressort dans le graphique ; la part de chaque application se lit sur une barre complète.
- [PC] Pastille : vermillon pendant l'écoute et pendant une réunion, une conférence ou une capture ; bleu pendant la transcription.
- [Android] Clavier et bulle aux couleurs du logo : micro vermillon sur le clavier, bulle d'encre au repos et vermillon à l'écoute.

## 0.22.0 — 2026-11-08

- [PC] Chaque mise à jour proposée affiche ses nouveautés (accueil et Réglages → Application) ; après l'installation, l'accueil montre ce qui a changé.
- [PC] Les nouveautés de chaque version restent consultables dans Réglages → Application, sous le bouton de mise à jour.
- [Android] Chaque mise à jour proposée affiche ses nouveautés (bandeau et section Mises à jour) ; après l'installation, l'application montre ce qui a changé.
- [Android] Les nouveautés de chaque version restent consultables dans la section Mises à jour.

## 0.21.0 — 2026-11-08

- [Android] Mises à jour sur clic, comme sur PC : vérification à l'ouverture puis toutes les 6 h, notification, téléchargement vérifié (taille, SHA-256, signature) puis installation par Android.

## 0.20.0 — 2026-11-07

- [PC] Réunions et conférences : les voix de la piste « Eux » sont distinguées (« Intervenant 1 », « Intervenant 2 »…), avec des noms à donner, repris dans le compte rendu. Réglage désactivé par défaut (Réglages → Réunions).
- [PC] « Distinguer les intervenants » après coup, pour un enregistrement fait sans le réglage.

## 0.19.0 — 2026-11-07

- [PC] Réglages découpés en sections, appliqués section par section, sans redémarrer.
- [PC] Zone de test en bas des réglages : ce que le moteur a entendu, le texte inséré, les temps et le coût de chaque dictée.

## 0.18.2 — 2026-11-07

- [Android] La bulle ne s'arrête plus sur une erreur du moteur ou du micro ; si elle s'arrête quand même, l'application le signale avec la raison donnée par Android.

## 0.18.1 — 2026-11-05

- [Android] Parakeet conseillé et proposé par défaut : le plus rapide et le plus fiable aux essais.

## 0.18.0 — 2026-11-05

- [Android] Parakeet et Vosk sur le téléphone, en plus des trois modèles Whisper ; réglages du PC qui les utilisent importés tels quels.

## 0.17.1 — 2026-11-05

- [Android] Bulle de dictée flottante : dicter sans changer de clavier, dans n'importe quelle application.
- [Android] Deux éditions : « clavier » (s'installe partout) et « bulle ».

## 0.16.0 — 2026-11-05

- [Android] Historique des dictées, dictionnaire et snippets modifiables sur le téléphone.
- [Android] Mode traduction (🌍) et Command Mode (maintenir ✨).
- [Android] Mots de passe et navigation privée : rien dans l'historique, rien envoyé au LLM.

## 0.15.0 — 2026-11-04

- [Android] Première version Android : clavier de dictée, transcription Whisper sur le téléphone, nettoyage par LLM.
- [Android] Clé API chiffrée par le téléphone ; import des réglages exportés depuis le PC.

## 0.14.1 — 2026-11-04

- [PC] Réécouter un passage d'une réunion ou d'une conférence (▶ sur chaque réplique).
- [PC] Prompt du compte rendu de conférence modifiable dans la page Prompts.

## 0.14.0 — 2026-11-04

- [PC] Conférences : enregistrement longue durée, ou import d'un fichier audio ou vidéo.
- [PC] Recherche dans toutes les réunions et conférences, et questions au LLM avec les sources citées.

## 0.13.1 — 2026-11-04

- [PC] Capture commentée : fenêtre active ou zone tracée à la souris, clics cerclés sur les images.
- [PC] Option (désactivée par défaut) : description des images par un LLM.

## 0.13.0 — 2026-11-04

- [PC] Capture commentée (Alt+Maj+A) : parler et dessiner sur l'écran, puis coller un texte et des images annotées.

## 0.12.2 — 2026-11-04

- [PC] Détection d'appel : enregistrement proposé quand Teams, Zoom, Discord… utilisent le micro.
- [PC] Écho du son du PC retiré de la piste du micro.
- [PC] Compte rendu dans la langue choisie.

## 0.12.1 — 2026-11-04

- [PC] Boutons radio des réglages des réunions alignés.

## 0.12.0 — 2026-11-04

- [PC] Réunions : enregistrement d'un appel (micro et son du PC), transcription en direct, compte rendu par le LLM.

## 0.11.0 — 2026-11-04

- [PC] Choix du moteur de transcription : Parakeet (PC sans carte graphique) et Vosk (vieux PC), en plus de Whisper.

## 0.10.0 — 2026-11-04

- [PC] Export et import des réglages (jamais les clés API).
- [PC] Liste des clés API enregistrées, à remplacer ou supprimer.
- [PC] Statistiques par application sur l'accueil.

## 0.9.1 — 2026-11-04

- [PC] Suggestions pour le dictionnaire tirées de l'historique.
- [PC] Mode traduction (Alt+Maj+T) : dicter dans une langue, insérer dans une autre.

## 0.9.0 — 2026-11-04

- [PC] Tous les réglages appliqués sans redémarrer (bouton Appliquer).
- [PC] « Vérifier les mises à jour » dans les réglages, installation avec progression.

## 0.8.0 — 2026-11-04

- [PC] Sons de début, de fin et d'annulation de la dictée.
- [PC] Musique et vidéos mises en pause pendant la dictée.
- [PC] Niveau du micro dans la pastille.
- [PC] Commandes vocales : « nouvelle ligne », « nouveau paragraphe », « annule la dernière dictée ».

## 0.7.2 — 2026-11-04

- [PC] « Réessayer » la dernière dictée (Alt+Maj+R) ; collage refusé : texte laissé dans le presse-papier.
- [PC] Mémoire graphique libérée après un temps sans dicter ou pendant un jeu en plein écran.
- [PC] Profil LLM de secours quand le fournisseur principal échoue.

## 0.6.1 — 2026-11-03

- [PC] Réglages LLM appliqués sans redémarrer ; « Tester ces réglages » avec diagnostic des erreurs.
- [PC] Profils LLM enregistrés ; serveurs du réseau local acceptés.
- [PC] Prompts système modifiables (page Prompts), testables sur un exemple.

## 0.5.1 — 2026-11-03

- [PC] Aucun changement visible : première mise à jour automatique.

## 0.5.0 — 2026-11-03

- [PC] Mises à jour signées : vérification régulière, installation sur un clic.
- [PC] Manuel d'utilisation complet dans le README.

## 0.4.2 — 2026-11-03

- [PC] Pages Dictionnaire, Snippets et Styles, appliquées sans recharger le modèle.
- [PC] Réglages complets : raccourcis, micro, modèle Whisper, carte graphique, démarrage avec Windows.

## 0.4.0 — 2026-11-03

- [PC] Fenêtre principale : accueil avec statistiques (mots dictés, temps gagné, coût) et historique avec le coût de chaque dictée.

## 0.3.1 — 2026-11-03

- [PC] Command Mode (AltGr + Ctrl droit) : une consigne dictée transforme le texte sélectionné.

## 0.3.0 — 2026-11-03

- [PC] Mode mains libres : double appui court pour dicter sans tenir la touche.
- [PC] Styles par application : consignes de nettoyage selon le programme actif.
- [PC] « Coller la version brute » (Alt+Maj+V).
- [PC] Fournisseur LLM au choix (DeepSeek, GLM, OpenAI, Mistral, OpenRouter, Ollama…) et coût suivi.

## 0.2.1 — 2026-11-03

- [PC] Snippets : dicter un déclencheur insère un texte fixe.
- [PC] Historique des 1000 dernières dictées.

## 0.2.0 — 2026-11-03

- [PC] Nettoyage du texte par un LLM : ponctuation, hésitations retirées ; consignes dictées jamais exécutées.
- [PC] Clé API rangée dans le Gestionnaire d'identifiants Windows.
- [PC] Dictionnaire personnel pour les noms et termes à reconnaître.

## 0.1.0 — 2026-11-03

- [PC] Première version : dictée en maintenant AltGr, transcription Whisper sur la carte graphique, texte collé là où vous écrivez.
