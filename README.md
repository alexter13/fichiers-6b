<div align="center">

# 📁 Fichiers-toolbox-6b

### L'explorateur de fichiers et la boîte à outils réseau Android **100 % sans publicité**

**🚫 Aucune publicité · 🚫 Aucun pistage · 🚫 Aucun compte à créer · 🚫 Aucun abonnement**

Gratuit, complet et respectueux de votre vie privée — édité par [6bernova](https://www.6bernova.fun)

### 👉 [Télécharger Fichiers-toolbox-6b](https://github.com/alexter13/fichiers-6b/raw/main/Fichiers6b.apk) 👈

*Lien direct, toujours la dernière version (actuellement **2.7.13**) · Android 8.0 ou plus récent · 10,2 Mo · [versions précédentes](https://github.com/alexter13/fichiers-6b/commits/main/Fichiers6b.apk)*

</div>

---

## 🆕 Nouveautés de la version 2.7.13

**Audit depuis le Wi-Fi**, suite :

- 🛡️ **Garde-fou** : la liaison au Wi-Fi est vérifiée après chaque étape. Si le Wi-Fi tombe, change de réseau ou se fait brider (quarantaine NAC), l'étape est déclarée **non valable** au lieu de conclure « rien ne répond », et l'audit s'arrête ; un re-test final le confirme
- 📒 **Journal horodaté** de chaque action (cible, port, résultat) et **empreintes SHA-256** du rapport et du journal, dans l'archive et le PDF : la preuve de ce que l'outil a fait
- 🗂️ **Annuaire** : lecture LDAP anonyme des contrôleurs de domaine joignables (comptes lisibles sans identifiant ?)
- 🌐 **Sorties hors TCP** : ping, NTP, DNS sur TLS et sur HTTPS ; portail captif servi en HTTP signalé
- ✅ **Plan d'action** priorisé (immédiat, sous 3 mois, planifié) avec le guide de l'ANSSI qui traite chaque constat
- 🧩 **Matrice des Wi-Fi** d'un même client (invités, interne, objets connectés) : qui atteint quoi, d'un coup d'œil
- 🩺 **Autodiagnostic** (30 s, sans balayage) : ce que ce téléphone sait faire sur ce Wi-Fi avant de lancer l'audit
- 🧪 Testé automatiquement à chaque version sur un **réseau d'entreprise simulé** (vrais paquets, pare-feu, DNS, annuaire) et sur un **émulateur Android**

### Version 2.7.12

**Audit depuis le Wi-Fi** (menu ☰ → *Réseau et équipements*, ou Outils réseau → *Tous les outils*) : ce qu'un visiteur ou un attaquant connecté au Wi-Fi d'une entreprise voit et atteint, en un seul lancement.

- ☑️ **Étapes à cocher** et trois profils : **Rapide** (environ 5 min), **Standard** (par défaut) et **Complet** (balayage étendu, ports étendus, identifiants par défaut) ; le choix est retenu
- 🎚️ **Rôle du Wi-Fi** (invités, interne, autre) : il règle la gravité des constats. Un contrôleur de domaine joignable est normal sur un Wi-Fi interne, critique sur un Wi-Fi invités
- 🎯 **Périmètre maîtrisé** : seules les adresses privées, celles du réseau du téléphone et celles que vous déclarez (plan d'adressage, retenu par client) sont testées ; une adresse publique donnée par le DNS interne est notée « hors périmètre », jamais contactée
- 🔗 **Connexions liées au Wi-Fi audité**, même quand Android préfère les données mobiles (portail captif, VLAN sans Internet) ; avant un portail captif, l'audit montre ce qui est accessible sans compte
- 📶 **Accès** : protection du Wi-Fi (clé partagée ou 802.1X), WPS, PMF, bornes suspectes, domaine et DNS internes annoncés par le DHCP
- 🧍 **Isolation entre clients** : appareils qui répondent (services, ping, refus de connexion, voisins IPv6) et, pour un verdict sûr, un **appareil témoin** (second téléphone avec « Partage Wi-Fi vers PC » ouvert)
- 🧱 **Cloisonnement (VLAN)** : contrôleurs de domaine (IPv4 et IPv6) et noms internes du DNS, plan déclaré, routeurs du chemin vers Internet, passerelles des plages privées, interfaces d'administration. Un réseau où seule la passerelle répond est balayé avant de conclure : c'est souvent l'interface du pare-feu, pas le réseau
- 👂 **Écoute passive** : requêtes de noms en diffusion (LLMNR, mDNS) et absence de « wpad » dans le DNS, qui exposent à l'usurpation de noms ; rien n'est émis
- 🔐 **Services sensibles** des appareils joignables (partages anonymes, SNMP public, bureau à distance, Telnet, bases sans mot de passe, TLS obsolète…) et, en profil Complet, **identifiants par défaut** : pages web (authentification et formulaires simples), SSH, Telnet, FTP, SNMP, 3 à 6 essais par service
- 🌐 **Sortie vers Internet** : adresse publique, ports sortants **confirmés par la réponse du serveur de test** (portquiz.net ou le vôtre), ports interceptés signalés à part, DNS extérieurs
- 📄 **Rapport** : synthèse « ce qu'un attaquant voit et atteint », constats de Critique à Info avec leur correction, **limites de l'audit** écrites noir sur blanc, **PDF** et **archive ZIP** (Markdown, CSV, JSON) à partager par mail ou autre ; le rapport s'ajoute aussi au dossier d'audit
- 🗂️ **Historique et comparaison** : chaque rapport est enregistré dans l'appli dès la fin ; « Comparer » montre les constats nouveaux ou disparus, les cibles et les ports qui ont changé entre deux audits
- ⏳ Tâche de fond avec notification, écran éteint possible, arrêt à tout moment (le rapport garde ce qui est relevé)

### Version 2.7.11

**Menu ☰ réorganisé et recherche des fonctions** :

- 🔎 **Rechercher une fonction**, en haut du menu : tapez un nom ou un mot courant (« doublons », « photo gps », « iperf », « vider cache »), sans vous soucier des accents. Les fonctions trouvées s'ouvrent d'un toucher, onglets des outils réseau compris, suivies des fiches du guide qui en parlent
- 🗂️ **Fonctions rangées par famille** : Stockage (avec l'analyse, les gros fichiers, les doublons, le nettoyage et la corbeille), Dossiers, Catégories, Favoris, Cloud et serveurs, Sauvegarde et transfert, Réseau et équipements, Sécurité et confidentialité
- 📁 **Groupes repliables** : touchez le titre d'un groupe pour le replier ; le menu s'en souvient
- 📖 Guide : fiche « Menu et recherche des fonctions »

### Version 2.7.10

**Effaceur de métadonnées** (Accueil → *Effaceur de métadonnées*, ou menu Partager d'Android → *Sans métadonnées*) :

- 🧹 **Une photo, plusieurs, un dossier entier ou une photo prise sur le moment**, et les documents PDF, Word, Excel, PowerPoint et LibreOffice
- 🔍 **Ce que contenait chaque fichier** avant nettoyage : position GPS (avec la carte), appareil, objectif, numéro de série, date de prise de vue, logiciel, auteur, propriétaire ; les informations sensibles en rouge
- 💾 **Où enregistrer** : Images/Sans métadonnées, un dossier de votre choix, ou à la place de l'original quand c'est possible ; noms aléatoires, suffixe, orientation conservée, partage automatique
- 📤 **« Sans métadonnées » dans le menu Partager** de toutes les applis : le fichier est nettoyé puis partagé, sans rien enregistrer

**Outils réseau** (Accueil → *Outils réseau* → *Tous les outils*) :

- 🧭 **Configuration réseau** : téléphone (adresses, trafic en direct, signal Wi-Fi), réseau (passerelle, DNS, DNS privé, bail DHCP, MTU, masque, plage, latence vers la box et vers Internet), Internet (adresse publique, opérateur, bloc d'adresses, ville estimée) ; le menu ⋮ de chaque adresse l'envoie vers les autres outils
- ⏱️ **Latence multiple** : box, DNS publics, Google, YouTube, Microsoft 365, GitHub, Claude… mesurés toutes les 2 secondes, avec moyenne, gigue et pertes ; ajoutez vos propres cibles
- 🌍 **GeoPing** : ping d'une adresse depuis des sondes du monde entier, de France ou d'un continent, sur une carte
- 🚀 **iPerf3** : débit en envoi ou en réception vers votre serveur « iperf3 -s » ou un serveur public (Scaleway, Lyon, Paris…), 1 à 8 flux
- ⏰ **Réveil à distance** : adresse ou diffusion dirigée, port au choix et mot de passe SecureOn
- 🍏 **Bonjour par appareil** et 📶 **bornes Wi-Fi groupées** par boîtier, nom, fabricant ou canal

### Version 2.7.9

**Détection des traqueurs** (Accueil → *Détection des traqueurs*, ou Outils réseau → *Tous les outils*) :

- 🔎 **Recherche** des traqueurs d'objets : AirTag, accessoires du réseau Localiser d'Apple, traqueurs du réseau Localiser de Google (Chipolo, Pebblebee, Moto Tag…), Samsung SmartTag, Tile ; modèle, état (séparé de son propriétaire ou non) et pile. Jusqu'à 15 minutes, écran éteint compris
- 🚨 **« Semble vous suivre »** : traqueur entendu au moins 3 fois en 30 minutes à plusieurs endroits ; « À surveiller » quand il reste longtemps au même endroit
- 📡 **Chercher** : jauge du signal, tendance (vous vous rapprochez ou vous éloignez) et bip
- 🔔 **Faire sonner** un traqueur séparé de son propriétaire (AirTag, accessoires Localiser, traqueurs Google)
- 🛡️ **Surveillance en arrière-plan** (facultative) : une courte écoute toutes les 15 minutes environ, et une notification si un traqueur semble vous suivre
- 🗺️ **Lieux** où il a été entendu, sur une carte ; conseils pour le neutraliser (pile, numéro de série par NFC) ; rapport à partager et constats dans le dossier d'audit
- 🔒 Tout reste sur le téléphone ; la seule connexion à un traqueur est la sonnerie, quand vous la demandez

### Version 2.7.8

**Outils réseau : toute la trousse dans un onglet** (Accueil → *Outils réseau*) :

- 🧰 **Onglet « Tous les outils »** en tête : une grille qui mène à chaque outil ; le bouton Retour d'un outil y ramène. Le Wi-Fi garde son onglet (connexion, analyse, test de débit, QR code)
- 🔎 **Whois** : bureau d'enregistrement et dates d'un domaine, ou titulaire, plage et contact d'abus d'une adresse IP (registres RDAP : RIPE, ARIN...)
- 🌍 **IP publique** : adresse vue d'Internet (IPv4 et IPv6), pays, nom inverse et opérateur, interrogés seulement à la demande
- 📡 **Bonjour** : tous les services annoncés sur le réseau (partages, imprimantes, scanners, Chromecast, AirPlay, Sonos, HomeKit, Home Assistant...)
- 🔌 **UPnP** : appareils du réseau, et ports que la box a ouverts vers Internet à leur demande, avec constat de sécurité (lecture seule)
- 🏠 **Accès à la box** : page d'administration, ports qui répondent, où trouver le mot de passe selon le modèle (Livebox, Freebox, Bbox, SFR, FRITZ!Box...) ; constats Telnet et HTTP. Jamais d'essai de mot de passe
- 🔐 **Mots de passe** : générateur (longueur, caractères, sans O/0 ni l/1, phrase de passe) avec sa robustesse ; rien n'est enregistré
- 🗺️ **Balayer une plage** : un autre sous-réseau ou une plage à travers un VPN (10.0.20.0/24, 192.168.1.10-50...)
- 🕒 **Historique des balayages** : chaque balayage daté, appareils apparus et disparus depuis le précédent, export CSV
- 📖 Guide : fiches « Outils réseau » et « Historique des balayages et autres plages » mises à jour

### Version 2.7.7

**L'appli par défaut d'Android, type par type** :

- 📂 **« Ouvrir avec »** : l'appli apparaît désormais quand une autre appli ouvre un fichier (pièce jointe Gmail, notification de téléchargement, gestionnaire de fichiers). Photo, vidéo, musique, texte et journaux, PDF, tableau CSV, JSON, base SQLite, archive, APK, certificat ; un type inconnu s'ouvre dans l'inspecteur. Un fichier du téléphone s'ouvre comme depuis son dossier (photos voisines, liste de lecture, modification sur place) ; le refermer ramène à l'appli d'origine
- ⚙️ **Réglages > Applications par défaut** : pour chaque type, l'appli qui l'ouvre d'office ; *Choisir* fait apparaître « Ouvrir avec », où l'on touche Fichiers-toolbox-6b puis « Toujours » (Android ne laisse aucune appli se désigner elle-même)
- ☁️ **Vos serveurs dans le sélecteur d'Android** : NAS, SFTP, FTP et WebDAV apparaissent dans la fenêtre « Ouvrir / Enregistrer » de toutes les applis, comme Google Drive : ouvrir (vidéo et PDF en continu), enregistrer, créer, renommer, supprimer. Le coffre-fort n'y figure jamais ; avec le verrouillage de l'appli, les serveurs n'apparaissent qu'après l'avoir ouverte. Réglable dans Réglages > Sécurité
- 🔗 **Liens** sftp://, smb://, ftp://, davs:// : ouvrent la connexion enregistrée au bon dossier, sinon une fiche préremplie (le mot de passe d'un lien n'est jamais repris) ; ssh:// ouvre le terminal
- 🧹 **« Libérer de l'espace »** des Paramètres > Stockage peut ouvrir le nettoyage de l'appli
- 📖 Guide : fiches « Ouvrir avec Fichiers-toolbox-6b » et « Mes serveurs dans le sélecteur d'Android »

### Version 2.7.6

**Analyse Wi-Fi : repérer les bornes suspectes** (Accueil → *Analyse Wi-Fi* → onglet *Sécurité*). Analyse passive : l'appli lit seulement ce que les bornes diffusent, rien n'est émis vers elles. Chaque constat dit aussi ce qui peut l'expliquer sans malveillance :

- 🎭 **Adresse qui change de nom** : une même borne qui annonce plusieurs réseaux en quelques minutes, signature des appareils qui se font passer pour les réseaux que cherchent les téléphones (type « Pineapple »)
- 👯 **Adresse clonée** : une même adresse de borne reçue sur deux canaux d'une même bande
- 🔤 **Nom imité** : un réseau dont le nom ne diffère du vôtre, ou d'un réseau où le téléphone s'est déjà connecté, que par des caractères qui se ressemblent (O et 0, l et 1, espace en trop, lettre cyrillique, caractère invisible) ; le piège est rendu visible
- 🏠 **Réseau connu, borne inconnue** : un réseau déjà utilisé (retenu à la connexion : nom, boîtier, protection) diffusé ici par un autre appareil, plus grave s'il est moins protégé. Réseaux d'opérateur (FreeWifi, SFR WiFi FON...) et partage de connexion d'un téléphone écartés
- ☕ **Faux hotspot** : réseau ouvert au nom de lieu public (gare, hôtel, café...), émis par une adresse aléatoire sans box derrière
- 📷 **Caméras** : bornes au nom ou au fabricant de caméra ou d'enregistreur, utile dans un logement loué
- 📶 **Coupures répétées malgré un bon signal** (surveillance du Wi-Fi) : brouillage ou appareil qui force les déconnexions ; la protection des trames de gestion (PMF) est conseillée
- 📡 **Localiser cette borne** : depuis un constat, la recherche de borne s'ouvre sur elle, avec son adresse quand plusieurs bornes portent le même nom
- 📖 Guide : fiche « Bornes suspectes »

### Version 2.7.5

**Analyse Wi-Fi : placer un répéteur, vérifier l'itinérance, prouver une amélioration** (Accueil → *Analyse Wi-Fi*) :

- 📍 **Relevé de placement** : à chaque endroit, *Noter ici* (onglet *Réseaux*, réseau filtré) ou *Mesurer ici* (onglet *Signal*) garde **toutes les bornes du réseau** : box, répéteurs, satellites de maillage. Un tableau donne chaque borne à chaque endroit, et l'appli conseille **où poser un répéteur** : là où la box arrive entre -60 et -67 dBm (assez fort pour bien la relayer, assez loin pour étendre la couverture). Avec plusieurs boîtiers, on choisit la box de référence. Le relevé survit à un arrêt de l'appli et s'exporte en CSV
- ⚡ **Débit réel au point** (au choix) : quelques secondes vers un de vos serveurs (NAS, SFTP, SMB, WebDAV) ou vers Internet, notées à côté des dBm, car un bon signal ne garantit pas un bon débit
- 🔔 **Bip et vibration** sur le réseau suivi : le bip accélère quand le signal monte, et le téléphone vibre quand il atteint le seuil choisi (-70, -65 ou -60 dBm) : on cherche l'emplacement sans regarder l'écran
- 🔀 **Itinérance** (maillage, répéteurs) : alerte quand le téléphone reste accroché à une borne faible alors qu'une autre du même réseau arrive 10 dB plus fort ; normes **802.11k, v et r** annoncées par chaque borne (fiche de la borne, encadré du réseau et diagnostic) ; signalement du téléphone resté en 2,4 GHz quand le 5 GHz arrive bien
- ⚖️ **Avant / après** (onglet *Outils*) : enregistrez l'état du Wi-Fi, changez un réglage (canal, emplacement, répéteur), enregistrez de nouveau : signal, débit négocié, canal, note du canal, voisins, débit mesuré et constats de sécurité, comparés ligne à ligne. La comparaison part dans le **compte rendu PDF**
- 📈 **Évolution** suivie sur 15 minutes ou **1 heure**, et **export CSV** de tous les balayages (horodatés, une ligne par borne)
- 📖 Guide : fiches « Placer un répéteur ou un satellite » et « Avant / après Wi-Fi »

### Version 2.7.4

**Analyse Wi-Fi : chercher le meilleur signal en se déplaçant** (Accueil → *Analyse Wi-Fi*, onglet *Réseaux*) :

- 🚶 **Mode « En déplacement »** : si la *Limitation de la recherche Wi-Fi* d'Android est levée, la liste se met à jour **toutes les 3 secondes** (contre 10 auparavant). Tant qu'elle est active (4 balayages par période de 2 minutes), plus aucun balayage automatique ne les consomme : ils sont **gardés pour le bouton « Actualiser ici »**, avec le nombre restant et l'attente affichés. La carte *Actualisation* explique comment lever la limite et ouvre directement les options pour les développeurs (ou *À propos du téléphone* s'il faut d'abord les afficher). Le mode est mémorisé
- 🎯 **Filtre par réseau** : puce *Réseau* (ou *Ne montrer que ce réseau* dans la fiche d'une borne) pour ne garder qu'un nom de réseau, sur toutes ses bornes et toutes les bandes ; un encadré donne le **meilleur signal reçu ici, par bande**, et chaque borne affiche son adresse pour distinguer box, répéteurs et mesh. L'onglet *Évolution* suit le même filtre
- 📶 **Signal en direct** de la borne à laquelle le téléphone est connecté, sans attendre les balayages
- ▲▼ **Gain ou perte** de chaque borne depuis la mesure précédente (à partir de 3 dB), pour savoir tout de suite si l'on s'approche ou s'éloigne
- 🛠️ Guide : nouvelle fiche de dépannage « La liste Wi-Fi ne suit pas quand je me déplace »

### Version 2.7.3

- 🗂️ **Doublons** : la règle du choix de la copie gardée est expliquée sous ses boutons (meilleur emplacement : DCIM, Pictures, Documents, Music, Movies avant les autres dossiers, eux-mêmes avant Download, WhatsApp, Telegram, Bluetooth ou un cache ; à égalité, la plus ancienne)
- 🗑️ **Dernier exemplaire** : cocher la dernière copie gardée d'un groupe demande confirmation, puis tout le groupe peut partir ; le bas de l'écran signale les groupes supprimés en entier
- ↕️ **Barre de défilement** à droite dans les doublons et le guide : on la fait glisser, ou on la touche, pour aller directement à un endroit de la liste

### Version 2.7.2

**🗂️ Doublons entièrement revus** (Accueil → *Doublons*) : un nouvel écran qui trouve les **fichiers** identiques, même sous un autre nom, et les **dossiers** copiés en double (« Photos 2023 » et sa copie de sauvegarde, par exemple ; seul le dossier le plus haut est signalé, pas chacun de ses sous-dossiers).

- ⚡ **Plus rapide** : seuls les fichiers de même taille sont comparés, d'abord par leur début et leur fin, puis par leur empreinte complète ; les empreintes sont gardées, un nouvel examen ne relit que les fichiers modifiés
- 📊 **Place récupérable** affichée, groupes rangés par place gagnée, onglets Fichiers et Dossiers, miniatures des photos
- ✅ **La bonne copie est gardée** : par défaut celle du meilleur emplacement (DCIM, Pictures, Documents avant Download, WhatsApp ou Telegram), ou la plus ancienne, ou la plus récente ; un geste suffit pour changer, et l'appli garde toujours au moins un exemplaire
- 🗑️ **Suppression groupée** des copies cochées, avec la confirmation habituelle et la corbeille
- 📁 **Où chercher** : stockage interne, carte SD, ou n'importe quel dossier (⋮ → *Chercher les doublons ici*) ; réglages : taille minimale, dossiers, fichiers cachés

### Version 2.7.1

**📖 Guide des fonctionnalités** (menu ☰ ou Accueil → *Guide*) : les 69 fonctions de l'appli, chacune expliquée dans une fiche (à quoi elle sert, comment faire pas à pas, où la trouver, astuce), rangées en 8 rubriques. Une recherche retrouve la bonne fiche (« reseau » trouve « réseau », « winscp » mène au serveur SFTP), le filtre **Nouveautés** montre les fonctions de la version, et le bouton **Ouvrir** mène directement à l'outil.

- ❓ **Bouton ? dans chaque outil** : sa fiche s'affiche par-dessus l'écran, avec ce qu'il faut autoriser (Wi-Fi, Position, Bluetooth, Shizuku, notifications, batterie…) et son **état en direct** (✓ réglé, ✗ à régler) ; un bouton règle chaque point, et les problèmes fréquents de l'écran suivent
- 🛠️ **Rubrique Dépannage** : 14 problèmes fréquents et leur solution (serveur qui refuse de démarrer, PC qui ne joint pas le téléphone, aucun journal syslog, interrupteur grisé « paramètres restreints », Shizuku arrêté, recherche Bluetooth ou Wi-Fi vide, service coupé par l'économie de batterie, câble console non reconnu, empreinte de serveur changée…)
- 📄 **Le guide en PDF** (sommaire, puis une page par rubrique), à partager ou à enregistrer dans Documents ; chaque fiche se partage aussi en texte
- 🐞 **Correction** : comparer deux fichiers d'un serveur (NAS, SFTP, Drive...) ou du coffre-fort pouvait rester bloqué sur la barre de progression ; les deux fichiers sont maintenant lus directement
- ℹ️ *À propos* cite les nouveaux composants libres (Apache MINA SSHD, SLF4J) et précise que l'autorisation « Position » sert aussi à la recherche d'appareils Bluetooth

### Version 2.7.0

**La boîte à outils réseau s'agrandit.** Six nouveaux outils ont chacun leur carte sur l'Accueil et leur ligne dans le menu : terminal, sauvegarde des configurations, réception syslog, vérification de site web, appareils Bluetooth et serveur SFTP. Les fichiers techniques, eux, s'ouvrent depuis l'explorateur.

**🖥️ Terminal** :

- 🔌 **SSH, Telnet et console série par câble USB** : le câble console d'un commutateur ou d'un pare-feu se branche sur le téléphone, sans pilote ni root (adaptateurs CDC-ACM, FTDI, Silicon Labs CP210x, WCH CH340/CH341, Prolific PL2303 ; de 9 600 à 115 200 bauds)
- 🗂️ **Plusieurs sessions en onglets**, qui restent ouvertes quand vous changez d'écran ; barre de touches (Échap, Tab, Ctrl+C, flèches, menu Ctrl), taille du texte réglable, émulation VT100 / xterm en couleurs
- 📋 Session **copiée, partagée ou enregistrée** dans *Documents/Fichiers 6b/Terminal* ; vos équipements enregistrés et vos serveurs SFTP s'ouvrent en un geste

**💾 Sauvegarde des configurations** :

- 📥 La configuration des **commutateurs, routeurs et pare-feu** est lue en SSH, sans rien modifier : **HPE Comware / H3C, Cisco IOS / IOS-XE** (mot de passe *enable* compris), **HPE Aruba CX, ProCurve / Aruba OS-Switch, FortiGate, MikroTik RouterOS, pfSense / OPNsense**, Linux ou toute autre commande
- 🗓️ **Sauvegarde quotidienne** : une version n'est enregistrée que si la configuration a changé (dates et compteurs ignorés) et une notification vous prévient d'un changement ou d'un échec ; 100 versions gardées par équipement dans *Documents/Fichiers 6b/Configurations*
- 🔍 **Comparaison de deux versions** : lignes ajoutées et retirées en couleur, différences seules ou texte complet, à partager. La même comparaison sert pour **deux fichiers texte quelconques** (sélectionnez-en deux → *Comparer les deux fichiers*)

**🩺 Surveillance de serveurs enrichie** :

- 🌐 **Pages web** (code de réponse, mot attendu dans la page, certificat interne accepté si vous le choisissez), **noms DNS** (résolveur du téléphone ou serveur au choix, adresse attendue) et **valeurs SNMP** comparées à un seuil, avec des modèles prêts à l'emploi : interface active, onduleur sur secteur, batterie d'onduleur, charge et disque d'un serveur Linux
- 📈 **Disponibilité sur 24 heures et sur 7 jours**, temps de réponse moyen et courbe de chaque contrôle
- 📱 **Widget d'écran d'accueil « Surveillance »** : l'état de tous les contrôles d'un coup d'œil, et un bouton *Vérifier*

**📜 Réception syslog** : le téléphone reçoit les journaux des équipements du réseau (UDP, port 5514 par défaut), les classe par gravité, les filtre et les enregistre dans *Documents/Fichiers 6b/Syslog*. Il comprend les formats RFC 3164 et RFC 5424, Comware, Cisco, MikroTik et FortiGate, et donne les commandes à copier pour régler Comware, Cisco, Aruba, FortiGate, MikroTik, pfSense / OPNsense et Linux (rsyslog).

**🔎 Vérification de site web** : passage en HTTPS et redirections, en-têtes de sécurité (HSTS, CSP, X-Frame-Options…), cookies, versions de TLS acceptées, certificat, fichier *security.txt*, échéance, verrouillage et DNSSEC du nom de domaine (RDAP). Les constats sont classés par gravité ; ajoutez-les au **dossier d'audit PDF** (nouveau chapitre *Sites web*) ou surveillez la page en un geste.

**📶 Appareils Bluetooth** : écoute passive des appareils Bluetooth à basse consommation (montres, écouteurs, capteurs, balises) avec fabricant et distance estimée. Les **localisateurs** (AirTag et réseau Localiser d'Apple, SmartTag Samsung, Tile, réseau Localiser de Google) sont repérés, et un localisateur **éloigné de son propriétaire** est signalé en tête. Nouveau chapitre *Bluetooth* du dossier d'audit.

**🧬 Fichiers techniques** :

- 🔢 **Vue hexadécimale** de n'importe quel fichier, avec recherche de texte ou d'octets (`4F 4B`), et **type réel** reconnu au contenu : un « .pdf » qui est en fait un programme est signalé (sélection → *Inspecter*, et dans *Propriétés*)
- 📊 Un appui suffit pour ouvrir un **CSV / TSV en tableau** (séparateur et encodage détectés, tri par colonne, filtre), un **JSON en arborescence** (json, geojson, har) ou une **base SQLite** (tables, structure, requêtes en lecture seule, sur une copie : le fichier d'origine n'est jamais modifié)

**📡 Serveur SFTP** : le téléphone partage le dossier de votre choix (Documents, Photos, Téléchargements ou tout le stockage) avec WinSCP, FileZilla ou la commande `sftp` d'un ordinateur du même réseau. Un seul compte protégé par mot de passe, **lecture seule** en option, empreinte de la clé du serveur affichée, arrêt automatique après 15 minutes sans activité.

**🧽 Cache des applis** :

- ⏰ **Nettoyage automatique** chaque jour, chaque semaine ou chaque mois, par Shizuku (sans prendre la main sur l'écran) ; les applis décochées sont laissées de côté et une notification donne la place libérée
- 📱 Libellés des Réglages de **Samsung (One UI), Huawei (EMUI), Oppo, OnePlus et Realme (ColorOS)** ajoutés à ceux d'Android d'origine et de Xiaomi

> **À savoir.** Android interdit aux applis les ports inférieurs à 1024 : la réception syslog écoute donc sur le port 5514 et le serveur SFTP sur le 2222 (les commandes proposées pour les équipements en tiennent compte). Au branchement d'un câble console, Android demande votre accord pour l'adaptateur USB. Sur les marques dont les écrans des Réglages ne sont pas reconnus, une appli est comptée en échec, sans rien toucher.

### Version 2.6.1

**Cache des applis, plus rapide et plus clair** :

- ⚡ **Nettoyage plus rapide** par les Réglages : l'appli réagit dès que l'écran change au lieu d'attendre, et patiente moins après chaque clic
- ⏱️ **Durée estimée** avant de lancer (d'après le rythme mesuré sur votre téléphone), puis **temps écoulé et temps restant** pendant le nettoyage
- 🎯 Choix rapide **« Plus de 50 Mo seulement »** : l'essentiel de la place tient souvent dans une dizaine d'applis, inutile de passer des minutes sur les petites
- 🔒 **Accès bloqué par Android ?** Pour une appli installée hors Play Store, Android grise l'interrupteur de l'accès aux données d'utilisation (« Contrôlé par les paramètres restreints »). L'écran donne maintenant la marche à suivre et ouvre directement la fiche de l'appli : ⋮ → *Autoriser les paramètres restreints*
- 🛠️ **Correction** : quand les Réglages tardaient à afficher la fiche suivante, l'appli précédente pouvait être vidée une seconde fois et comptée à la place de la suivante

> **Pour aller encore plus vite** : avec Shizuku démarré, le nettoyage se fait directement, en quelques secondes pour toutes les applis. Par les Réglages, réduire les trois *Échelle d'animation* à 0,5x (Options pour les développeurs) raccourcit chaque étape.

### Version 2.6.0

**Nouveau nom : Fichiers-toolbox-6b.** L'appli fait désormais bien plus qu'explorer des fichiers, son nom le dit. La mise à jour s'installe par-dessus l'ancienne version : réglages, connexions, coffre-fort et sauvegardes sont conservés, et les dossiers gardent leur nom (*Documents/Fichiers 6b*, *Téléchargements/Fichiers 6b reçus*).

**Cache des applis** (Accueil ou menu → *Cache des applis*) :

- 🧽 La **place prise par le cache de chaque application**, de la plus gourmande à la plus légère, avec le total
- ☑️ Cochez celles à nettoyer (vos choix sont retenus), puis **un seul bouton** vide leur cache ; la place libérée s'affiche à la fin
- 🛡️ Seul le **cache** est vidé : ni comptes, ni données, ni réglages des applis. Le nettoyage passe par la fiche de chaque appli dans les Réglages, refuse toute confirmation qui parlerait d'effacer des données, et s'arrête d'un appui
- ⚙️ À activer une fois : l'*accès aux données d'utilisation* (pour lire les tailles), puis le service d'accessibilité *Fichiers-toolbox-6b : nettoyage du cache* ; avec Shizuku démarré, le nettoyage se fait directement, sans parcourir les Réglages

**Analyse Wi-Fi** :

- 📡 **Réseaux « à 0 dBm »** : Android garde parfois dans sa liste des réseaux dont il n'a pas mesuré le signal et les donne à 0 dBm, une valeur impossible. L'appli les présentait comme « excellents » et à « 0 m ». Ils sont maintenant marqués *non mesuré*, en gris et en fin de liste, et ne faussent plus la note des canaux
- 🏠 Un **réseau masqué** émis par le même boîtier qu'un réseau nommé est signalé (« même boîtier que … ») : les box diffusent souvent de tels réseaux pour leurs répéteurs
- 🔄 **Bouton Actualiser** : un nouveau balayage à la demande. Android n'en accepte que 4 par période de 2 minutes ; au-delà, l'appli indique dans combien de secondes réessayer

> **À savoir.** Le nettoyage par accessibilité lit les écrans des Réglages tels que les affichent Android d'origine et Xiaomi (MIUI, HyperOS) ; sur d'autres marques, une appli dont l'écran n'est pas reconnu est comptée en échec, sans rien toucher. Sur Android 13 et plus, une appli installée hors Play Store doit d'abord recevoir l'autorisation *Paramètres restreints* (fiche de l'appli → ⋮) pour que son service d'accessibilité puisse être activé.

### Version 2.5.0

**Une boîte à outils pour qui administre un réseau**, en plus de l'explorateur. Tout se trouve sur l'Accueil et dans le menu.

**Outils réseau** (Accueil → *Outils réseau*) :

- 🧮 **Sous-réseaux** : adresse du réseau, masque, première et dernière adresse, découpage en sous-réseaux égaux ou à masques variables, en IPv4 et IPv6
- 🔏 **Certificat** : lit le certificat présenté par un serveur (HTTPS, LDAPS, Bureau à distance, SMTP…) : validité, noms couverts, chaîne, anciennes versions de TLS encore acceptées. Ouvre aussi les fichiers `.cer`, `.pem`, `.pfx`… depuis l'explorateur
- ✉️ **Messagerie** : contrôle la protection d'un domaine contre l'usurpation (SPF, DKIM, DMARC, MTA-STS), avec la correction à apporter
- 🛤️ **Route** : les étapes entre le téléphone et un serveur, avec le temps de réponse de chacune
- 📟 **SNMP** : nom, description, durée de marche et **état de chaque port** d'un commutateur, d'un NAS ou d'un onduleur (SNMP v1 et v2c, lecture seule)
- 📶 **QR code Wi-Fi** : un code à scanner pour donner l'accès à un réseau sans dicter le mot de passe

**Nouveaux écrans** :

- 🔀 **Proxy (partage de connexion)** : un PC relié au téléphone par câble USB, point d'accès ou Bluetooth sort sur Internet **par la connexion du téléphone**. Proxy SOCKS5 (pour sing-box : configuration et QR code fournis) et **proxy HTTP** (pour un navigateur ou un logiciel, sans rien installer). Le proxy peut **démarrer seul** dès que le partage de connexion est activé, et une **tuile des Réglages rapides** le lance sans ouvrir l'appli
- ⌨️ **Commandes SSH** : sur un serveur déjà enregistré en SFTP, lancez une commande et lisez sa sortie. Favoris prêts à l'emploi (`df -h`, `uptime`, `qm list`…), modifiables
- 🩺 **Surveillance de serveurs** : une liste d'adresses, de ports et de certificats vérifiés toutes les 15 minutes environ. **Notification** quand un service tombe, quand il revient, et quand un certificat expire dans moins de 30 jours
- 📑 **Dossier d'audit (PDF)** : un seul document réunit la découverte du réseau et son audit, l'analyse Wi-Fi, les certificats, la messagerie et les équipements lus en SNMP, avec **page de garde** (client, date, auditeur, logo) et synthèse des constats classés par gravité
- 💾 **Export des réglages plus complet** : l'export de configuration et *Changer de téléphone* emportent aussi les réglages du proxy, les noms donnés aux appareils, l'historique des débits, le journal Wi-Fi, la carte de couverture, la surveillance et les favoris SSH

> **À savoir.** Android n'autorise pas une vérification en arrière-plan plus fréquente que toutes les 15 minutes, et l'espace encore quand le téléphone est en veille prolongée : une alerte peut arriver avec retard. Le proxy ne démarre seul que s'il a d'abord été mis en veille (bouton *Démarrer* ou tuile) ; après un redémarrage du téléphone, un appui sur la tuile suffit. Le dossier d'audit reprend les relevés faits depuis l'ouverture de l'appli : préparez-le avant de la fermer. SNMP v3 n'est pas pris en charge.

### Version 2.3.0

**Neuf ajouts autour du réseau** (Accueil → *Analyse Wi-Fi*, onglets *Sécurité* et *Outils*) :

- 🕵️ **Bornes suspectes** : l'onglet *Sécurité* signale votre réseau émis par un boîtier sans lien avec votre borne (ni adresse dérivée, ni même fabricant), et les réseaux voisins diffusés à la fois chiffrés et ouverts. Écoute passive, rien n'est émis
- 👁️ **Journal de surveillance** : laissez-le tourner quelques heures ; chaque **coupure** (avec sa durée), **changement de borne**, **chute de signal** ou **perte d'Internet** est noté avec l'heure. Une notification reste affichée tant qu'il tourne
- 🗄️ **Débit interne** : mesure l'envoi et la réception entre le téléphone et un de **vos serveurs** déjà enregistrés (SMB, SFTP, FTP, WebDAV), sans passer par Internet. Comparé au test de débit, il dit si le frein vient du Wi-Fi ou de la ligne
- 🕘 **Historique des débits** : chaque mesure est gardée avec la date, le réseau et le signal ; graphique, filtre et export CSV
- 📉 **Latence en continu** : temps de réponse de la box et d'Internet seconde par seconde, **gigue** et **pertes**, avec un avis clair avant une visio
- 🗺️ **Carte de couverture** : choisissez une photo ou un plan du logement, puis touchez l'endroit où vous êtes ; chaque point garde le signal mesuré. La carte se partage en image
- 📄 **Compte rendu PDF** : connexion, diagnostic, bornes, note des canaux, sécurité, signal, débits et journal réunis dans un document à partager
- 🏷️ **Noms des appareils** (*Découverte du réseau*) : donnez un nom à chaque appareil ; ceux jamais vus sur ce réseau portent l'étiquette **Nouveau**
- 📱 **Widget Wi-Fi** pour l'écran d'accueil : signal, débit négocié, bande et canal

> **À savoir.** Écran éteint, le journal ne note que les coupures et les reconnexions. Android ne donne plus l'adresse matérielle des autres appareils : hors machines Windows et Samba, un appareil est reconnu à son adresse IP, et réapparaît comme nouveau s'il en change. Le widget n'affiche le nom du réseau que si l'appli est ouverte ou si la surveillance tourne.

### Version 2.2.0

**L'analyse Wi-Fi s'enrichit** (Accueil → *Analyse Wi-Fi*) :

- 🏷️ **Réseaux** : le **fabricant** de chaque borne (Sagemcom, Freebox, TP-Link…), reconnu sans connexion grâce à une table embarquée, et une **distance théorique** en champ libre, pour comparer deux bornes
- 💯 **Canaux** : une **note sur 100** devant chaque canal (100 = aucun voisin)
- 🧭 **Signal** : un **cadran à aiguille** de -100 à -20 dBm, avec le minimum, la moyenne et le maximum de la session
- 📈 **Évolution** (nouvel onglet) : le niveau de **toutes les bornes** à chaque balayage, sur 15 minutes, par bande
- 🧰 **Outils** (nouvel onglet) :
  - 🩺 **Diagnostic Wi-Fi** : signal, débit, bande, canal, sécurité, adresse IP, réponse de la box, du DNS et d'Internet ; chaque constat est classé et accompagné d'un conseil
  - ⚡ **Test de débit** : latence, gigue, débit descendant et montant (mesure vers les serveurs de Cloudflare, lancée uniquement à votre demande ; consomme des données)
  - 🎯 **Recherche de borne** : cadran, tendance (« vous vous rapprochez / vous vous éloignez ») et bip qui s'accélère quand le signal monte
  - 💻 **Appareils connectés** : qui est sur votre réseau
  - 🌐 **Interface de la box** : ouvre la page d'administration de la box dans le navigateur

> La distance est calculée comme s'il n'y avait aucun obstacle : un mur ou un plancher la fausse largement.

### Version 2.1.1

**La mise à jour est vérifiée à chaque ouverture de l'appli :**

- 🔄 **À chaque ouverture** (démarrage, ou retour dans l'appli), Fichiers-toolbox-6b regarde si une version plus récente est publiée. Jusqu'à la 2.1.0, il ne le faisait qu'au démarrage complet et au plus une fois toutes les 12 heures : une version publiée entre-temps n'était pas vue
- 📶 **Une vérification qui échoue ne bloque plus rien** : sans réseau au moment de l'ouverture, l'ouverture suivante réessaie
- ⏳ **« Plus tard »** : la proposition revient au prochain démarrage de l'appli, ou quand vous y revenez après plus de 10 minutes ; *Réglages → Rechercher une mise à jour maintenant* la repropose à tout moment
- 🪟 La fenêtre « Mise à jour disponible » **n'interrompt plus** une boîte de dialogue ouverte ni une copie en cours : elle attend que la place soit libre
- 🔓 Si Android demande d'autoriser l'installation, la mise à jour est reproposée dès le retour des réglages
- ℹ️ **Réglages → Mises à jour** : date de la dernière vérification et sa réponse (à jour, version disponible, ou motif de l'échec)

### Version 2.1.0

**Analyse Wi-Fi** (Accueil → *Analyse Wi-Fi*, ou Outils réseau → Wi-Fi) :

- 📡 **Réseaux** : toutes les bornes à portée en 2,4, 5 et 6 GHz, avec canal, largeur, norme, sécurité, WPS et signal ; filtre par bande, tri par signal, canal ou nom ; détail d'une borne (adresse, plage de fréquences, flux MIMO, nombre d'appareils connectés et occupation du canal quand la borne les annonce)
- 📊 **Canaux** : graphique d'occupation de chaque bande et **canal conseillé pour votre borne**. Les voisins comptent selon leur signal, une box qui diffuse plusieurs noms n'est comptée qu'une fois, les canaux soumis à la détection de radars sont signalés, et l'appli ne conseille pas de changer pour un gain infime
- 📶 **Signal** : détails de la connexion (débits négociés, norme, sécurité, adresses), courbe du signal sur 5 minutes, changements de borne, et **relevé de couverture** pièce par pièce
- 🔒 **Sécurité** : constats tirés de ce que les bornes annoncent (réseau ouvert, WEP, WPA de première génération, TKIP, WPS, trames de gestion non protégées, réseau du même nom que le vôtre moins protégé, réseaux faibles à portée)
- 📤 **Export** : compte rendu à partager, ou à enregistrer avec le relevé CSV dans *Documents/Fichiers 6b*
- 🛡️ Écoute passive uniquement : rien n'est émis vers les réseaux observés et aucun mot de passe n'est testé. L'ancien onglet Wi-Fi demandait, sur Android 13 et plus, une autorisation insuffisante pour lister les réseaux voisins : corrigé, et l'autorisation « Appareils à proximité » n'est plus déclarée

**Sauvegarde du téléphone vers Google Drive**, revue de bout en bout contre un simulateur de son API (coupures, quotas, surcharges) :

- 🚀 **Google Drive : sauvegarde beaucoup plus rapide.** La 2.0.2 relisait tout le dossier de destination deux fois par fichier envoyé ; un dossier n'est plus lu qu'une fois, et chaque fichier demande deux requêtes au lieu de quatre
- 🎬 **Gros fichiers (vidéos) envoyés par blocs, avec reprise** : après une coupure du Wi-Fi, un arrêt de l'appli ou une suspension par Android, l'envoi reprend où il s'était arrêté. Le fichier est lu directement sur le téléphone (il fallait autant d'espace libre que sa taille), « Arrêter » est immédiat et l'avancement s'affiche en pourcentage
- 📶 **« En Wi-Fi uniquement » vaut aussi pour « Sauvegarder maintenant »** : sans Wi-Fi, la sauvegarde attend et l'écran le dit ; si le Wi-Fi décroche en route, elle se suspend au lieu de continuer en données mobiles
- 💽 **Drive plein** : prévenu avant de lancer (espace libre comparé à ce qui reste à envoyer) ; en cours de route, arrêt net avec un message clair, et ce qui est déjà envoyé reste restaurable
- 🔁 Surcharges passagères de Google (429 / 503) : nouvelle tentative automatique
- ⏱️ **Android 15 et plus** limite à 6 heures par jour les transferts en arrière-plan : la sauvegarde l'indique, continue par étapes et repart à pleine vitesse dès que vous ouvrez l'appli
- 🔑 Connexion à Google Drive refusée : le motif donné par Google est affiché, au lieu de « Connexion annulée »
- 📁 **FTP / FTPS** : un envoi refusé par le serveur en fin de transfert (disque plein, quota) n'est plus compté comme réussi
- 🧹 **Libérer de l'espace** : avant de retirer un fichier du téléphone, sa présence est relue sur le serveur à l'instant

### Version 2.0.2

- ☁️ **Google Drive reste proposé comme destination** de la sauvegarde du téléphone et des sauvegardes automatiques, même après un redémarrage ou une mise à jour de l'appli (il fallait auparavant l'avoir rouvert depuis l'accueil, sinon la liste des destinations restait vide)
- 💬 **Un bouton grisé dit toujours pourquoi** : sur l'écran « Sauvegarde du téléphone », le motif s'affiche juste au-dessus (destination à choisir, mot de passe trop court, mots de passe différents, aucun dossier coché)
- ➕ Boutons **« Connecter Google Drive »** et **« Ajouter un NAS / serveur »** directement dans la section Destination ; une destination supprimée depuis est signalée

### Version 2.0.1

Corrections de la sauvegarde du téléphone, trouvées en revérifiant la 2.0 de bout en bout :

- 🕒 **Dates d'origine restaurées sur tous les serveurs**, y compris WebDAV / Nextcloud (qui datent les fichiers du jour de l'envoi) : la sauvegarde contient désormais la liste des dates d'origine
- 📏 **Taille de la sauvegarde exacte** dans le bandeau « Restaurer » (la 2.0 affichait la taille envoyée lors de la dernière sauvegarde) ; **l'espace libre est vérifié avant de commencer**, en ne comptant que ce qui manque sur le téléphone
- 🧩 Un fichier refusé par le serveur n'empêche plus la sauvegarde d'être restaurable (le nombre de fichiers non envoyés est indiqué)
- ⏹️ Google Drive et WebDAV : « Arrêter » est immédiat et ne laisse plus de fichier tronqué sur la destination
- 🔐 Coffre-fort ou configuration momentanément illisibles : les photos et documents sont sauvegardés quand même, et la configuration de la sauvegarde n'est jamais remplacée par une version vide
- 📱 Android 12 et plus : l'assistant Google de copie vers un nouveau téléphone ne transfère plus les données de l'appli (mots de passe liés au téléphone, illisibles ailleurs) ; passez par la sauvegarde ou par « Changer de téléphone »

### Version 2.0

- 💾 **Sauvegarde complète du téléphone** (Accueil → *Sauvegarde du téléphone*) vers **Google Drive**, votre NAS (SMB), un serveur SFTP / FTPS ou WebDAV (Nextcloud...) : dossiers choisis (appareil photo, images, documents, enregistrements, WhatsApp...), **connexions, favoris et réglages**, **coffre-fort**. Configuration et coffre partent **chiffrés par votre mot de passe** (AES-256)
- 🔁 **Seules les nouveautés sont envoyées**, automatiquement chaque jour ou chaque semaine (en Wi-Fi, pendant la charge si vous le souhaitez), ou à la demande. Rien n'est jamais effacé de la sauvegarde
- 📲 **Restauration sur un autre téléphone** : ouvrez le dossier de la sauvegarde dans Fichiers-toolbox-6b, un bandeau **« Restaurer »** apparaît. Chaque fichier retrouve son dossier et **sa date d'origine** (galerie dans le bon ordre) ; rien de ce qui est déjà sur le téléphone n'est écrasé ; connexions et coffre-fort sont réimportés avec le mot de passe
- 🕒 **Dates conservées en SMB et FTPS** : les fichiers envoyés vers un NAS ou un serveur FTPS (sauvegardes automatiques comprises) gardent désormais leur date de modification
- ☁️ Google Drive : si l'autorisation expire (7 jours tant que l'appli est en test chez Google), la sauvegarde se met en pause et repart d'elle-même dès que vous touchez « Renouveler »

### Version 1.9

- 📄 **PDF vraiment nettoyés avant partage** (« Partager sans métadonnées ») : le fichier est réécrit, ce qui atteint aussi les informations rangées dans les parties compressées. Sont retirés : titre, auteur, sujet, mots-clés, logiciels, dates, champs personnalisés (société...), **toutes les métadonnées XMP**, données privées des logiciels de mise en page (Illustrator, Photoshop...), **auteurs des commentaires et surlignages** (remplacés par « Auteur ») ; l'identifiant interne du fichier est renouvelé. Texte, pages, champs de formulaire et pièces jointes sont conservés
- 📷 **Photos intégrées aux PDF** (applis de numérisation, exports d'images) : position GPS, appareil, numéros de série et dates de prise de vue retirés de chaque photo, **sans recompression**
- 🔒 **PDF protégé par mot de passe** : il n'est jamais envoyé sans avoir été nettoyé ; un message explique pourquoi et propose le partage normal si vous le souhaitez
- 📦 **Toutes les versions sur la page [Releases](https://github.com/alexter13/fichiers-6b/releases)** : notes, APK et empreinte de chaque version. L'appli y télécharge ses mises à jour, avec repli automatique sur le dépôt si la page est indisponible ; lien « Toutes les versions » dans *À propos*
- 🧪 **Qualité** : plus de 325 vérifications automatiques contre de vrais serveurs (SMB, SFTP, FTPS, WebDAV, SNMP, DNS, MQTT...) et sur des fichiers de référence contrôlés par des outils indépendants (exiftool, qpdf, pdfinfo, LibreOffice, 7-Zip), plus des tests de l'interface
- ℹ️ *À propos* : liens cliquables et liste complète des composants libres utilisés

### Version 1.8

- 🛡️ **Audit de sécurité du réseau local** (depuis la découverte du réseau) : Telnet et FTP en clair, FTP anonyme, **SMBv1**, signature SMB non exigée, **partages accessibles sans mot de passe** (et modifiables), SNMP « public », bureau à distance sans NLA, VNC, Redis, MQTT, Elasticsearch et API Docker sans authentification, TLS 1.0/1.1, certificats expirés, SHA-1 ou RSA 1024. Gravité, correction proposée et **rapport partageable**. Vérifications en lecture seule, sans essai de mot de passe
- 🧰 **Outils réseau de terrain** : ping, test de ports avec bannières, **DNS** (A, AAAA, MX, TXT, NS, CNAME, PTR, SRV, CAA, sur le serveur de votre choix), **informations Wi-Fi** (canal, signal, norme, sécurité, réseaux voisins et canal le moins encombré), **réveil à distance des PC** (Wake-on-LAN)
- 📍 **Partager sans métadonnées** : position GPS, appareil, numéro de série, dates et auteur retirés des photos (JPEG, PNG, WebP, HEIC) **sans recompression**, auteur, société et auteurs des commentaires retirés des documents Word, Excel, PowerPoint, LibreOffice et PDF. L'original reste intact
- 🔍 **Analyse d'un APK avant installation** : éditeur et certificat de signature, autorisations sensibles, capacités à risque (accessibilité, administrateur, lecture des SMS...), **alerte si la signature diffère de l'appli déjà installée** (contrefaçon), comparaison avec l'empreinte publiée par l'éditeur
- 📱 **Changer de téléphone** : connexions, favoris, réglages, sauvegardes auto, **coffre-fort** (chiffrés) et dossiers choisis (photos, documents, WhatsApp...) transférés par QR code ; sur le nouveau téléphone chaque fichier retrouve son dossier et sa date, les fichiers déjà présents sont ignorés
- 🧹 **Rangement automatique** : règles simples (dossier, type, ancienneté, nom) pour trier les Téléchargements par type, envoyer à la corbeille les vieilles captures d'écran ou APK, etc. Aperçu avant de lancer, exécution quotidienne en option, rien n'est supprimé définitivement
- ⚡ **Raccourcis** : tuiles des réglages rapides (Partage Wi-Fi, Recevoir par QR, Coffre-fort) et raccourcis par appui long sur l'icône
- ☁️ **Google Drive** : l'expiration de l'autorisation (7 jours tant que l'appli est en test chez Google) est détectée ; une notification et un bouton « Renouveler » relancent les sauvegardes en un geste
- ✅ L'empreinte d'un fichier est vérifiée automatiquement si vous avez copié celle publiée par l'éditeur

### Version 1.7

- 📲 **Envoyer des fichiers d'un téléphone à l'autre par QR code** : sélectionnez, l'écran affiche un QR code, l'autre téléphone le scanne et reçoit tout par le Wi-Fi, sans Internet, sans compte et sans câble. Fonctionne aussi vers un **iPhone** ou un téléphone sans l'appli (une page de téléchargement s'ouvre, avec un bouton « Tout télécharger »)
- 🗜️ **Parcourir les 7z, RAR et TAR comme un dossier** : ouvrir une photo ou un document sans tout extraire (7z, RAR, TAR, TAR.GZ, TAR.BZ2, TAR.XZ, GZ, BZ2, XZ)
- 📦 **RAR 5 et RAR 7 pris en charge** (format par défaut de WinRAR depuis des années), y compris les archives à mot de passe et à noms chiffrés
- 🗜️ **Créer des archives 7z et TAR.GZ** en plus du ZIP (compatibles 7-Zip, WinRAR, macOS et Linux ; noms accentués conservés)
- 🧹 **Libérer de l'espace après la sauvegarde automatique** (option) : les photos déjà sauvegardées depuis plus de 30, 90, 180 ou 365 jours sont retirées du téléphone, **uniquement après vérification sur le serveur** (même taille, fichier inchangé depuis l'envoi)

### Version 1.6

- 🎬 **Vidéos et musiques du NAS lues en continu** (SMB, SFTP, FTPS, WebDAV, Google Drive, coffre-fort) : lecture immédiate et avance rapide, sans télécharger le fichier
- 🖼️ **Miniatures des photos du NAS, de Nextcloud ou du serveur SFTP**, gardées en cache (150 Mo max)
- ✏️ **Modifier un fichier du serveur avec Word, Excel ou toute autre appli** : à votre retour, Fichiers-toolbox-6b propose de renvoyer la nouvelle version (sans jamais écraser une version modifiée entre-temps sur le serveur)
- 📂 **Accès à `Android/data` et `Android/obb` sans root** grâce à Shizuku (sauvegardes de jeux, fichiers d'applications)
- 📡 **Détection du réseau local améliorée** : noms des PC et NAS (NetBIOS et Bonjour/mDNS), box identifiée, type d'appareil reconnu (NAS, Proxmox, PC Windows, Mac, imprimante, serveur Linux...), accès direct à l'interface d'administration, balayage beaucoup plus rapide
- 🔋 **Sauvegardes fiables sur Xiaomi, Huawei, Samsung, Oppo, Vivo** : détection de l'économie de batterie et accès direct aux bons réglages
- 🧾 **Journal d'erreurs local** : en cas de problème, le rapport reste sur le téléphone ; vous le lisez et décidez de l'envoyer ou non

### Version 1.5

- 💾 **Sauvegarde automatique** de vos photos et documents vers votre **NAS, Nextcloud, serveur SFTP ou Google Drive** : en Wi-Fi seulement, en charge si vous voulez, toutes les 1 à 24 h ; seuls les fichiers nouveaux ou modifiés partent, rien n'est supprimé sur le serveur
- 🧹 **Nettoyeur** : dossiers vides, caches de miniatures, fichiers temporaires, APK déjà installés, vieux téléchargements — avec aperçu avant suppression
- 📲 **Changement de téléphone facilité** : export de toute la configuration (connexions, favoris, réglages, sauvegardes) dans un fichier chiffré
- 🔐 **Sauvegarde du coffre-fort** en ZIP AES-256 et **restauration** en un geste (« Extraire dans le coffre-fort »)
- 🕶️ **Confidentialité renforcée** : photos, vidéos et musiques du coffre (ou d'un serveur) lues **dans l'appli**, copies déchiffrées effacées dès que vous la quittez, noms de fichiers masqués dans les notifications de l'écran verrouillé
- 📶 Partage Wi-Fi et découverte réseau fonctionnent aussi quand le téléphone sert de **point d'accès**

### Version 1.4 — sécurité renforcée

- 🔐 **Coffre-fort chiffré** (AES-256-GCM) déverrouillé par empreinte, visage ou code
- 🔑 **Verrouillage de l'application** et **mots de passe protégés par biométrie**
- 🧾 **Vérification de l'identité des serveurs** (empreinte SSH, certificat TLS FTPS/WebDAV) avec alerte en cas de changement
- ☁️ **WebDAV** : Nextcloud, kDrive, pCloud, NAS
- 📡 **Découverte du réseau** et liste des partages SMB, **partage Wi-Fi vers PC**
- 🗜️ **7z, RAR, TAR.GZ/BZ2/XZ** + protection contre les archives piégées
- 📊 **Analyse du stockage** en carte, **lecteurs PDF et audio/vidéo** intégrés
- 🦠 Vérification **VirusTotal**, **mode confidentiel**, mises à jour **vérifiées** (SHA-256 + signature)

---

## 🚫 Zéro publicité, zéro pistage — vraiment

La plupart des explorateurs de fichiers gratuits du Play Store se financent par la publicité : bannières, vidéos plein écran, fenêtres surgissantes, et souvent des traqueurs qui analysent votre utilisation.

**Fichiers-toolbox-6b n'en contient aucun :**

- ❌ **Aucune publicité** : ni bannière, ni vidéo, ni pop-up, ni « version Pro » pour les retirer
- ❌ **Aucun traqueur ni statistique** : aucune bibliothèque d'analyse (Google Analytics, Firebase, Facebook SDK…) n'est intégrée
- ❌ **Aucun compte** à créer, aucune inscription, aucun e-mail demandé
- ❌ **Aucun abonnement**, aucun achat intégré, aucune fonction bloquée
- ✅ **Vos fichiers restent sur votre téléphone** : l'application ne communique qu'avec les serveurs que **vous** configurez (Google Drive, NAS, serveur SFTP…), avec GitHub pour ses mises à jour, et avec les services que vous lancez vous-même (test de débit, latence en continu, vérification VirusTotal, annuaire RDAP des noms de domaine)

---

## 📥 Installation

1. Sur le téléphone, touchez **[Télécharger Fichiers-toolbox-6b](https://github.com/alexter13/fichiers-6b/raw/main/Fichiers6b.apk)** : le fichier `Fichiers6b.apk` se télécharge.
2. Ouvrez le fichier téléchargé (notification ou dossier **Téléchargements**).
3. Si Android le demande, autorisez votre navigateur à **installer des applications inconnues**, puis revenez en arrière et touchez **Installer**.
4. Si **Google Play Protect** affiche un avertissement (normal pour une application hors Play Store) : touchez **Plus de détails** → **Installer quand même**.
5. Au premier lancement, touchez **Accorder l'accès** puis activez **Accès à tous les fichiers**. Cette autorisation est indispensable à tout explorateur de fichiers sur Android 11 et plus.

#### 🔄 Mises à jour automatiques

Inutile de revenir sur cette page : **à chaque ouverture, l'application regarde si une nouvelle version est publiée**, vous prévient (« Mise à jour disponible ») et l'installe en un geste. Vos réglages, connexions et favoris sont conservés. La date de la dernière vérification est affichée dans *Réglages → Mises à jour*.

---

## ✨ Fonctionnalités

### 🏠 Accueil
- Espace utilisé et libre de chaque stockage (interne, carte SD, clé USB)
- Catégories avec compteurs : **Images, Vidéos, Audio, Documents, Archives, APK, Applications, Téléchargements, Corbeille**
- Accès rapide aux dossiers courants et à vos favoris, fichiers récents en vignettes
- **Guide des fonctionnalités et aide de chaque écran** (bouton ?) : chaque fonction expliquée pas à pas, autorisations en direct, dépannage, guide en PDF
- **Menu rangé par famille et recherche des fonctions** : retrouver n'importe quel outil par son nom ou un mot courant

### 📂 Navigation
- Stockage interne, **carte SD**, **clé USB OTG** et racine du système
- **Onglets** multiples et **double volet** (deux dossiers côte à côte)
- Affichage **liste ou grille**, **miniatures** des photos, vidéos et applications
- Tri par nom (tri naturel : fichier2 avant fichier10), taille, date ou type
- Fichiers cachés, filtre instantané, favoris, **raccourcis de dossiers sur l'écran d'accueil**

### 🛠️ Gestion des fichiers
- **Copier, couper, coller, renommer, supprimer**, sélection multiple
- **Renommage en lot** (numérotation, rechercher / remplacer, aperçu)
- **Corbeille** : les fichiers supprimés sont restaurables
- Gestion des doublons à la copie : remplacer, ignorer ou garder les deux
- Copies longues en arrière-plan avec barre de progression et notification

### 📄 Fichiers et outils
- **Éditeur de texte** intégré (txt, log, json, xml, scripts…) avec recherche
- **Visionneuse d'images** : balayage, zoom au pincement
- **Propriétés** détaillées : taille, droits, emplacement
- **Empreintes MD5, SHA-1, SHA-256, SHA-512** calculées en une lecture, comparées automatiquement à l'empreinte copiée (vérifier un téléchargement)
- **Effaceur de métadonnées** et **Partager sans métadonnées** (GPS, appareil, numéro de série, auteur...) : photos, lots, dossiers, appareil photo, documents Office et PDF ; entrée « Sans métadonnées » dans le menu Partager d'Android
- **Analyse d'un APK** : signataire, autorisations sensibles, cohérence avec l'appli installée
- **Recherche** dans tous les sous-dossiers, avec jokers `*` `?` et recherche dans le contenu des fichiers texte
- **Gros fichiers** : les 200 fichiers qui prennent le plus de place
- **Doublons** : fichiers identiques et dossiers copiés en double, place récupérable, copie gardée au meilleur emplacement, suppression groupée vers la corbeille
- **Applications installées** : sauvegarder l'APK, partager, désinstaller
- **Fichiers techniques** : vue hexadécimale avec recherche, type réel reconnu au contenu (extension trompeuse signalée), tableaux CSV / TSV, arborescence JSON, bases SQLite en lecture seule, comparaison de deux fichiers texte

### 🗜️ Archives
- **ZIP, 7z, RAR (de RAR 1.5 à RAR 7, RAR 5 compris), TAR, TAR.GZ / TGZ, TAR.BZ2, TAR.XZ, GZ, BZ2, XZ** : extraction ici ou dans un sous-dossier
- **Parcourir toutes ces archives comme un dossier** et ouvrir un fichier sans tout extraire ; ZIP, 7z et RAR **protégés par mot de passe**
- Créer un **ZIP** (avec **mot de passe AES-256** en option), un **7z** (meilleure compression) ou un **TAR.GZ**
- **Protection contre les archives piégées** : chemins `../` et liens symboliques bloqués, arrêt automatique des « bombes de décompression » (taux de compression anormal, espace disque insuffisant, nombre d'entrées excessif)

### 🎬 Lecteurs intégrés
- **Lecteur PDF** (défilement continu, zoom)
- **Lecteur audio et vidéo** (liste de lecture avec les autres médias du dossier)

### ☁️ Cloud et réseau
- **Google Drive** : Mon Drive, Partagés avec moi, Drives partagés ; les Google Docs / Sheets / Slides s'ouvrent en Word / Excel / PowerPoint
- **WebDAV** : **Nextcloud, ownCloud, kDrive (Infomaniak), pCloud, Koofr, NAS Synology / QNAP**
- **SMB** : partages Windows et NAS (Synology, QNAP…)
- **SFTP** (SSH) : mot de passe ou clé privée
- **FTPS / FTP**
- **Découverte du réseau** : détection automatique des NAS et serveurs du Wi-Fi (SMB, SFTP, FTP, WebDAV) et **liste des partages** d'un serveur, connexion pré-remplie en un geste
- **Audit de sécurité** des appareils détectés (une vingtaine de vérifications, rapport Markdown à partager ou enregistrer)
- **Analyse Wi-Fi** : réseaux à portée (2,4 / 5 / 6 GHz) avec fabricant et distance théorique, occupation et note des canaux, canal conseillé, cadran et suivi du signal, relevé et carte de couverture, évolution de toutes les bornes, constats de sécurité et bornes suspectes, diagnostic de la connexion, test de débit, débit interne, historique des débits, latence en continu, recherche de borne, journal de surveillance, compte rendu PDF et relevé CSV, widget d'écran d'accueil, actualisation à la demande ; les réseaux dont Android ne donne pas le signal sont signalés comme tels
- **Audit depuis le Wi-Fi** : isolation entre clients, cloisonnement des VLAN, services sensibles, usurpation de noms, sortie vers Internet, rapport PDF et ZIP, historique et comparaison
- **Outils réseau** : configuration réseau détaillée, ping, latence multiple en continu, ports, DNS, Whois, IP publique, trace de route, GeoPing depuis le monde entier, débit iPerf3, Bonjour, UPnP, accès à la box, connexion Wi-Fi et QR code Wi-Fi, réveil à distance (port, SecureOn), calcul de sous-réseaux, lecture de certificats, contrôle de la messagerie d'un domaine (SPF, DKIM, DMARC), lecture SNMP, générateur de mots de passe
- **Proxy SOCKS5 et HTTP** : la connexion du téléphone pour un PC relié en USB, point d'accès ou Bluetooth ; démarrage automatique avec le partage de connexion, tuile des Réglages rapides
- **Terminal** SSH, Telnet et **console série par câble USB** (CDC-ACM, FTDI, CP210x, CH340/CH341, PL2303), sessions en onglets
- **Commandes SSH** sur les serveurs enregistrés en SFTP, avec favoris
- **Sauvegarde des configurations** des commutateurs, routeurs et pare-feu (Comware, Cisco, Aruba, FortiGate, MikroTik, pfSense / OPNsense...) : quotidienne, une version à chaque changement, comparaison des versions
- **Réception syslog** des équipements du réseau : classement par gravité, filtre, enregistrement
- **Surveillance de serveurs** : ping, port, échéance de certificat, page web, nom DNS et valeur SNMP, avec notifications, disponibilité sur 24 h et 7 jours et widget d'écran d'accueil
- **Vérification de site web** : HTTPS, en-têtes de sécurité, cookies, versions de TLS, certificat, security.txt, échéance du nom de domaine
- **Appareils Bluetooth** à proximité, avec repérage des localisateurs (AirTag, SmartTag, Tile...)
- **Dossier d'audit en PDF** : page de garde, synthèse des constats et tous les relevés réunis (réseau, Wi-Fi, sites web, Bluetooth...)
- **Envoi vers un téléphone par QR code** : le destinataire scanne et reçoit les fichiers par le Wi-Fi (avec Fichiers-toolbox-6b : dossier « Téléchargements/Fichiers 6b reçus » ; sans l'appli ou sur iPhone : page de téléchargement). Adresse secrète à usage unique (jeton 128 bits), seuls les fichiers choisis sont visibles, arrêt automatique après 15 min d'inactivité
- **Partage Wi-Fi vers PC** : récupérez (et déposez) des fichiers du téléphone depuis le navigateur d'un ordinateur, sans câble ni logiciel
- **Serveur SFTP** : le téléphone partage un dossier avec WinSCP, FileZilla ou un script, sur le réseau local
- Copier et déplacer **entre tous les emplacements** : téléphone ↔ Drive ↔ Nextcloud ↔ NAS ↔ serveur

### 💾 Sauvegarde automatique
- Choisissez un dossier (Appareil photo, Captures d'écran, Documents, Téléchargements ou n'importe quel dossier) et une destination (NAS SMB, SFTP, FTPS, WebDAV/Nextcloud, Google Drive)
- Fréquence de 1 à 24 h, **Wi-Fi uniquement** et **en charge uniquement** en option, batterie faible respectée
- Envoi **incrémental** (seuls les nouveaux fichiers ou modifiés), écriture sous nom temporaire puis renommage : jamais de fichier tronqué sur le serveur
- **Aucune suppression sur le serveur** ; bilan affiché après chaque passage
- **Libérer de l'espace** (option désactivée par défaut, confirmation demandée) : retire du téléphone les fichiers sauvegardés depuis plus de 30, 90, 180 ou 365 jours, seulement s'ils sont inchangés depuis l'envoi et présents sur le serveur avec la même taille (vérifié juste avant ; au moindre doute, le fichier est gardé)

### 🧹 Nettoyeur
- **Cache des applis** : taille du cache de chaque application et nettoyage des applis cochées en une fois (service d'accessibilité ou Shizuku), sans toucher à leurs données ; durée estimée, temps restant, choix rapide des plus gros caches, nettoyage automatique avec Shizuku
- Dossiers vides, caches de miniatures (`.thumbnails`), fichiers temporaires et téléchargements interrompus, verrous Office, `Thumbs.db`
- APK dont l'application est déjà installée, anciens gros téléchargements (à vérifier, non cochés par défaut)
- Aperçu détaillé avant de nettoyer ; APK et téléchargements passent par la corbeille

### 📲 Transfert et sauvegarde
- **Export de la configuration** (connexions avec mots de passe, favoris, réglages, sauvegardes automatiques) dans un fichier `.f6b` chiffré **AES-256-GCM** (clé dérivée du mot de passe par PBKDF2, 600 000 itérations)
- **Sauvegarde du coffre-fort** en ZIP chiffré AES-256, restauration directe dans le coffre
- **Changer de téléphone** : tout transférer vers le nouveau téléphone par QR code (configuration et coffre chiffrés, fichiers remis à leur place)
- **Sauvegarde du téléphone** vers Google Drive, NAS ou serveur (incrémentale, automatique ou à la demande, en Wi-Fi uniquement si vous le souhaitez ; sur Google Drive, une grosse vidéo interrompue reprend où elle s'était arrêtée) et **restauration** sur n'importe quel téléphone
- **Rangement automatique** par règles (tri par type, déplacement, corbeille des fichiers anciens)

### 📂 Android/data et Android/obb (Shizuku)
- Depuis Android 11, ces dossiers sont interdits à tous les explorateurs ; avec l'application gratuite **Shizuku** (démarrée par le débogage sans fil, sans root), Fichiers-toolbox-6b peut les parcourir, copier et modifier
- Parcours guidé : installation, démarrage, autorisation

### 📊 Analyse du stockage
- **Carte proportionnelle** (treemap) : chaque dossier est un rectangle à la taille de ce qu'il occupe ; touchez pour descendre dans l'arborescence

### 🎨 Personnalisation
- Thème clair, sombre ou automatique, **6 couleurs d'accent**, couleurs Material You
- **Noir pur AMOLED** pour économiser la batterie, affichage compact

### 🔗 Intégration Android
- Sert de **sélecteur de fichiers** pour les autres applications
- Reçoit les fichiers **partagés** depuis n'importe quelle application
- **Tuiles des réglages rapides** (Recevoir par QR, Partage Wi-Fi, Coffre-fort, Proxy) et **raccourcis** de l'icône (Recevoir par QR, Partage Wi-Fi, Coffre-fort, Outils réseau)

---

## ☁️ Google Drive — accès sur invitation

La connexion à Google Drive est réservée aux comptes Gmail autorisés par l'éditeur (application en phase de test auprès de Google). **Demandez l'ajout de votre adresse Gmail à 6bernova.**

À la première connexion, Google affiche « Google n'a pas validé cette application » : touchez **Continuer**. Toutes les autres fonctions marchent sans aucune inscription.

Tant que l'application est en test chez Google, **l'autorisation expire au bout de 7 jours**. Fichiers-toolbox-6b vous prévient la veille, met les sauvegardes Drive en pause si elle a expiré et propose **« Renouveler »** (accueil ou notification) : un geste suffit, les sauvegardes reprennent aussitôt.

---

## 🔒 Confidentialité et sécurité

- **Aucune donnée collectée**, aucune statistique, aucun traqueur, aucune publicité
- 🔐 **Coffre-fort chiffré** : vos fichiers sensibles chiffrés en **AES-256-GCM** (noms compris), invisibles de la galerie, des autres applications et d'un PC branché en USB ; ouverture par empreinte, visage ou code
- 🔑 **Verrouillage de l'application** par biométrie ou code de l'appareil, avec délai de reverrouillage réglable
- 🛡️ **Mots de passe des connexions** chiffrés (AES-256) par le Keystore matériel d'Android, et en option **déchiffrables uniquement après authentification biométrique**
- 🕶️ **Mode confidentiel** : pas de capture d'écran, aperçu masqué dans les applications récentes
- 🧾 **Identité des serveurs vérifiée** : empreinte de la clé SSH et du certificat TLS (FTPS, WebDAV) présentée à la première connexion ; alerte rouge et connexion bloquée si elle change (protection contre l'interception)
- ⚠️ Avertissement clair pour les protocoles non chiffrés (FTP, WebDAV en http://)
- 🧾 **Journal d'erreurs 100 % local** : aucun envoi automatique, le rapport n'est transmis que si vous le décidez, après l'avoir lu
- 🦠 **Vérification VirusTotal** : seule l'empreinte SHA-256 du fichier est consultée, le fichier n'est jamais envoyé
- 📉 **Latence en continu** : un ping par seconde vers votre box et vers `1.1.1.1` (résolveur public de Cloudflare), uniquement pendant que la mesure tourne
- 👁️ **Journal de surveillance, historique des débits, carte de couverture, noms des appareils** : conservés dans l'espace privé de l'appli, jamais envoyés. Le journal demande l'autorisation « Position » pour noter le nom du réseau et la borne (exigence d'Android) ; la position elle-même n'est jamais lue
- ⚡ **Test de débit** : mesure vers `speed.cloudflare.com`, uniquement quand vous touchez *Lancer le test* ; aucun fichier ni identifiant n'est envoyé, seulement des données de remplissage. Le diagnostic Wi-Fi ouvre une connexion à `github.com` pour vérifier l'accès à Internet
- 🩺 **Surveillance de serveurs, commandes SSH, lecture SNMP, certificats, messagerie** : l'appli ne contacte que les adresses que vous indiquez (et le serveur DNS choisi pour le contrôle de messagerie). La communauté SNMP n'est pas enregistrée ; les commandes SSH emploient les identifiants de la connexion SFTP, chiffrés comme les autres
- 🔀 **Proxy** : le trafic du PC relié traverse le téléphone sans être lu ni enregistré ; par défaut le proxy n'écoute que sur le lien vers le PC, et un identifiant peut être exigé
- 🧽 **Cache des applis** : l'*accès aux données d'utilisation* ne sert qu'à lire la taille du cache de chaque appli. Le service d'accessibilité ne regarde que les écrans des Réglages, et seulement pendant un nettoyage que vous lancez ; il ne lit rien d'autre, ne saisit rien et n'envoie rien
- 🖥️ **Terminal et sauvegarde des configurations** : les identifiants des équipements sont chiffrés comme ceux des connexions ; la lecture d'une configuration ne modifie rien et les versions restent sur le téléphone. Telnet, non chiffré, est signalé comme tel
- 🔎 **Vérification de site web** : l'appli ne contacte que le site indiqué et, pour l'échéance du nom de domaine, l'annuaire RDAP de son registre (trouvé dans la liste publique de l'IANA, `data.iana.org`, à défaut `rdap.org`)
- 📶 **Appareils Bluetooth** : écoute passive, aucune connexion à un appareil, rien n'est envoyé ; la position du téléphone n'est jamais lue
- 📡 **Serveur SFTP et réception syslog** : joignables seulement depuis le réseau local et seulement quand vous les démarrez ; le serveur SFTP n'ouvre que le dossier choisi, sans terminal ni commandes
- 📦 **Mises à jour vérifiées** : empreinte SHA-256 et certificat de signature contrôlés avant chaque installation
- Google Drive : connexion officielle via les services Google ; aucun mot de passe ne transite par l'application

> ⚠️ Le coffre-fort est stocké dans l'espace privé de l'application : **désinstaller l'application ou effacer ses données détruit définitivement le coffre**. Faites régulièrement une *sauvegarde du coffre-fort* (Réglages) et gardez-la hors du téléphone.

---

## ❓ Questions fréquentes

**C'est vraiment gratuit ?** Oui, sans publicité ni achat intégré, et ça le restera.

**Pourquoi « Accès à tous les fichiers » ?** C'est l'autorisation qu'Android exige pour qu'un explorateur puisse gérer tous vos dossiers. Sans elle, l'application ne verrait que ses propres fichiers.

**Pourquoi ce n'est pas sur le Play Store ?** L'application est distribuée directement par son éditeur. Les mises à jour sont intégrées à l'application.

**Puis-je voir le dossier `Android/data` ?** Android le réserve au système depuis la version 11, pour tous les explorateurs. Fichiers-toolbox-6b y accède quand même grâce à Shizuku (voir ci-dessous), sans rooter le téléphone.

**Comment changer de téléphone ?** Deux façons. Les deux téléphones côte à côte : sur l'ancien, Accueil → *Changer de téléphone* ; sur le nouveau, *Recevoir (QR)* et scannez le code (même Wi-Fi, sans Internet). Ou à distance : *Sauvegarde du téléphone* vers Google Drive ou votre NAS, puis sur le nouveau téléphone ouvrez le dossier de la sauvegarde et touchez « Restaurer ». Dans les deux cas, chaque fichier retrouve son dossier et sa date.

**La sauvegarde du téléphone remplace-t-elle celle de Google ?** Non, elle la complète : Android ne permet à aucune application de copier les données internes des autres applis (conversations, SMS, contacts). La sauvegarde Google du téléphone s'en charge ; Fichiers-toolbox-6b sauvegarde vos fichiers (photos, documents, médias WhatsApp...), ses propres réglages et le coffre-fort, là où vous le choisissez.

**La sauvegarde du téléphone affiche « Suspendue par Android » ?** À partir d'Android 15, le système limite à 6 heures par jour les transferts de données d'une appli en arrière-plan. La sauvegarde continue alors par étapes ; ouvrez Fichiers-toolbox-6b pour qu'elle reparte à pleine vitesse. Rien n'est perdu : seuls les fichiers manquants sont envoyés (sur Google Drive, même une grosse vidéo reprend où elle s'était arrêtée).

**L'appli ne me propose pas une mise à jour qui vient de sortir ?** GitHub met jusqu'à 5 minutes à diffuser une nouvelle version. Depuis la 2.1.1, l'appli vérifie à chaque ouverture ; *Réglages → Mises à jour* indique quand elle l'a fait pour la dernière fois et ce qu'elle a trouvé. Les versions 2.1.0 et précédentes ne vérifiaient qu'une fois toutes les 12 heures : touchez *Réglages → Rechercher une mise à jour maintenant*.

**Où trouver une ancienne version ?** Dans l'[historique du fichier `Fichiers6b.apk`](https://github.com/alexter13/fichiers-6b/commits/main/Fichiers6b.apk) : chaque version publiée y a sa ligne, avec son APK. Les versions jusqu'à la 2.0.2 sont aussi sur la page [Releases](https://github.com/alexter13/fichiers-6b/releases).

**Pourquoi un PDF n'est-il pas partagé « sans métadonnées » ?** Il est protégé par un mot de passe ou chiffré : ses informations ne peuvent pas être retirées sans le mot de passe du propriétaire. Plutôt que de l'envoyer tel quel à votre insu, l'appli refuse et vous laisse choisir le partage normal.

**Comment accéder à Android/data ?** Installez Shizuku, démarrez-le (Options pour les développeurs → Débogage sans fil, l'appli Shizuku guide), puis dans Fichiers-toolbox-6b : menu → *Android/data (Shizuku)*. À refaire après chaque redémarrage du téléphone (limite d'Android).

**Les sauvegardes ne partent pas sur mon Xiaomi / Samsung ?** Ouvrez *Sauvegarde automatique* : un encadré indique si l'économie de batterie bloque l'appli et ouvre directement le bon réglage.

**La sauvegarde automatique supprime-t-elle quelque chose ?** Jamais : elle ne fait qu'ajouter ou mettre à jour des fichiers sur la destination.

**Le partage Wi-Fi est-il sûr ?** Il n'est accessible que depuis votre réseau local, protégé par un mot de passe aléatoire renouvelé à chaque démarrage, et s'arrête seul après 30 minutes d'inactivité. Le trafic n'étant pas chiffré, ne l'utilisez pas sur un Wi-Fi public.

**Mes RAR ne s'ouvrent pas ?** Depuis la 1.7, tous les formats RAR sont lus (RAR 1.5 à RAR 7). Seule exception : les archives créées avec un dictionnaire géant (option WinRAR 7 de plus d'1 Go) dépassent la mémoire d'un téléphone ; un message l'indique clairement.

**Pourquoi l'appli peut demander la « Position » ?** Uniquement sur les écrans *Analyse Wi-Fi* et *Appareils Bluetooth* : Android ne donne la liste des réseaux Wi-Fi voisins (et le nom du réseau connecté), ni les annonces Bluetooth, qu'aux applis autorisées à connaître la position exacte, localisation activée. Pour le Bluetooth, Android 12 et plus demande aussi l'autorisation « Appareils à proximité ». L'appli ne lit jamais votre position, et ces listes ne quittent le téléphone que si vous les partagez vous-même. L'onglet « Signal » de l'analyse Wi-Fi fonctionne sans cette autorisation.

**La liste des réseaux Wi-Fi ne se met à jour que toutes les 30 secondes ?** C'est une limite d'Android : 4 balayages par période de 2 minutes. Le bouton *Actualiser* en lance un à la demande, dans cette limite. Elle se lève dans *Options pour les développeurs → Limitation de la recherche Wi-Fi*. Les appareils connectés aux bornes ne sont pas visibles : il faudrait une carte Wi-Fi en mode moniteur, ce qu'un téléphone ne permet pas.

**Un réseau est marqué « non mesuré » ?** Android l'a gardé dans sa liste sans relever son signal, et le donne à 0 dBm, une valeur impossible : un signal reçu est toujours négatif (−30 dBm au mieux, collé à la box). Rien ne dit qu'il est proche. Les réseaux masqués de ce type viennent souvent d'une box voisine, ou de la vôtre (l'appli l'indique quand elle reconnaît le boîtier).

**Pourquoi le nettoyage du cache demande un service d'accessibilité ?** Android ne permet à aucune appli de vider le cache d'une autre. Le service fait à votre place ce que vous feriez à la main : ouvrir la fiche de chaque appli dans les Réglages et toucher *Vider le cache*. Avec Shizuku démarré, il n'est pas nécessaire. Pour l'activer sur Android 13 et plus, autorisez d'abord les *Paramètres restreints* dans la fiche de l'appli (⋮).

**L'accès aux données d'utilisation est grisé (« Contrôlé par les paramètres restreints ») ?** Android le bloque pour toute appli installée hors Play Store. Essayez une fois de l'activer (Android refuse), puis ouvrez la fiche de l'appli (Paramètres → Applications → Fichiers-toolbox-6b), touchez ⋮ en haut à droite → *Autoriser les paramètres restreints*, et recommencez. Ce déblocage vaut aussi pour le service d'accessibilité.

**Le nettoyage du cache est long ?** Par les Réglages, l'appli ouvre la fiche de chaque appli : comptez 1 à 3 secondes par appli. Démarrez Shizuku pour un nettoyage direct en quelques secondes, ou cochez *Plus de 50 Mo seulement* : la plupart de la place est libérée sans traiter les petites applis.

**L'audit de sécurité est-il risqué pour mes appareils ?** Non : il ne fait que des lectures (bannières, négociations de protocole, accès invité ou anonyme, communautés SNMP par défaut) et n'essaie aucun mot de passe. N'auditez qu'un réseau qui vous appartient ou pour lequel vous avez une autorisation.

**Quel câble pour la console série ?** Un câble console USB (USB vers RJ45 ou vers DB9, puce FTDI, Silicon Labs CP210x, WCH CH340/CH341 ou Prolific PL2303), ou le port console USB de l'équipement (Cisco, HPE et Aruba récents), relié au téléphone par un adaptateur USB-C (OTG). Au branchement, Android demande votre accord pour l'adaptateur. Cisco, HPE Comware, ProCurve et FortiGate parlent à 9 600 bauds ; Aruba CX, MikroTik et la plupart des serveurs à 115 200.

**Pourquoi la réception syslog écoute sur le port 5514 et pas 514 ?** Android interdit aux applis les ports inférieurs à 1024. Réglez l'équipement pour qu'il envoie ses journaux au port 5514 du téléphone : l'écran donne la commande pour chaque marque. Un équipement qui ne sait envoyer que vers le port 514 ne peut pas joindre le téléphone directement.

**Le serveur SFTP est-il sûr ?** Le trafic est chiffré (SSH) et le serveur n'accepte qu'un compte, protégé par un mot de passe tiré au hasard ; il n'ouvre que le dossier choisi, sans terminal ni commandes, et s'arrête seul après 15 minutes sans activité. Vérifiez à la première connexion que l'empreinte annoncée par WinSCP ou FileZilla est celle affichée par l'appli. Il reste joignable par tout appareil du même réseau : évitez de le démarrer sur un Wi-Fi public, ou choisissez *Lecture seule*.

**Le nettoyage automatique du cache ne se fait pas ?** Il passe uniquement par Shizuku, qui doit être démarré (à refaire après chaque redémarrage du téléphone). Sinon, le passage est sauté et une notification l'indique ; *Cache des applis* affiche le compte rendu du dernier passage.

**Pourquoi l'appli demande l'accès à l'appareil photo ?** Uniquement pour scanner le QR code d'un envoi entre téléphones, au moment où vous appuyez sur « Scanner ». Le scanner est intégré (ZXing) : il fonctionne hors ligne et n'utilise pas les services Google.

---

## ✅ Vérifier l'authenticité

- Empreinte SHA-256 de l'APK 2.7.13 : `0c4b4f59e75cbb9f0abad33e46bf65a905e4638eb7e45b2e11b8654a10fc4717`
- Certificat de signature (SHA-256) : `B6:B9:3D:81:05:8F:BD:C4:00:4D:05:87:8E:6F:0D:35:37:89:C4:AC:6B:03:FF:9D:89:2B:C4:0D:95:5E:FB:EB`

<div align="center">

**Fichiers-toolbox-6b** · © 2026 [6bernova](https://www.6bernova.fun) · Fait en France 🇫🇷 · **Sans publicité, pour de vrai.**

</div>
