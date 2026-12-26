---
layout: default
lang: fr
title: Politique de confidentialité — Tivicast
app: Tivicast
app_url: /universal-tv-cast/
autre_langue: /universal-tv-cast/privacy
autre_langue_nom: English
---

# Politique de confidentialité de Tivicast

<p class="maj">Dernière mise à jour : 26 décembre 2026</p>

Tivicast (anciennement Universal TV Cast) est une appli pour Android et iPhone, accompagnée d'un programme pour ordinateur (Tivicast pour PC, voir section 11), éditée par **{{ site.editeur }}** ({{ site.pays }}). Le responsable du traitement des données est **{{ site.editeur }}**, joignable à l'adresse **[{{ site.confidentialite }}](mailto:{{ site.confidentialite }})**. Cette page explique quelles données l'appli utilise, pourquoi, et comment les contrôler.

**En résumé :** pas de compte, pas de publicité, pas de mesure d'audience, et aucun serveur de l'éditeur : rien n'est envoyé à l'éditeur, ni depuis le téléphone, ni depuis l'ordinateur. L'appli parle directement à ta télé sur ton Wi-Fi, et à quelques services publics pour trouver des affiches, des sous-titres, des chaînes, des radios et des photos, sans jamais leur dire qui tu es.

## 1. Ce qui reste sur ton téléphone

L'appli enregistre **uniquement sur ton appareil** :

- ton historique de lecture et l'endroit où tu t'es arrêté (pour « Reprendre ») ;
- tes favoris, tes sites, tes chaînes et listes de chaînes, et l'adresse de tes listes ou abonnements IPTV (identifiants compris, puisqu'ils font partie de l'adresse que tu as saisie) ;
- les ordinateurs et disques réseau que tu as ouverts (adresse, nom, identifiant) ; leur **mot de passe est chiffré** par une clé que seul ce téléphone détient ;
- tes réglages, ta personnalisation (couleurs, écran d'attente, photos choisies) et tes ambiances ;
- les cookies et données des sites que tu visites dans le navigateur intégré.

Ces données ne sont **jamais envoyées** à l'éditeur. Elles sont supprimées si tu désinstalles l'appli ou effaces ses données dans les réglages d'Android.

**Sauvegardes :** comme la plupart des applis, Tivicast laisse la sauvegarde automatique d'Android copier ses données dans ton compte Google (si tu l'as activée dans Android), pour les retrouver sur un nouveau téléphone. Les mots de passe réseau y restent illisibles hors de ton téléphone. Tu peux aussi faire toi-même une sauvegarde dans un fichier (*Réglages › Sauvegarder mes données*), à l'endroit que tu choisis ; elle ne contient pas les mots de passe réseau.

**Contrechamp :** Contrechamp, une autre appli du même studio, peut lire sur ton téléphone la liste des films et séries que tu peux regarder avec Tivicast (seulement leurs identifiants TMDB) ; rien n'est envoyé hors du téléphone.

## 2. Ton réseau local

Pour trouver tes télés, l'appli les cherche **sur ton réseau Wi-Fi local** (protocoles DLNA/UPnP et, dans les versions Google Play et iPhone, Google Cast). Pour envoyer une vidéo, ton téléphone la sert lui-même à la télé sur ce réseau local. Pour lire les films de ton ordinateur ou de ton disque réseau (NAS), l'appli s'y connecte directement, avec l'identifiant que tu as saisi. Ces échanges restent sur ton réseau local.

**Google Cast** (versions Google Play et iPhone) : pour piloter les télés et appareils Google Cast, l'appli utilise la bibliothèque Google Cast de Google, qui peut échanger des informations techniques avec Google selon ses propres règles ([règles de confidentialité de Google](https://policies.google.com/privacy?hl=fr)).

## 3. Le navigateur intégré

Le navigateur sert à repérer les vidéos des sites que tu visites. Comme avec n'importe quel navigateur, les sites visités reçoivent ton adresse IP et peuvent poser leurs cookies (gardés sur ton téléphone) : leurs propres règles de confidentialité s'appliquent. La recherche passe par DuckDuckGo. Le blocage des publicités (réglable) se fait sur ton téléphone, sans service extérieur.

## 4. Services en ligne utilisés

Pour certaines fonctions, l'appli interroge directement des services publics. Elle leur envoie seulement ce qu'il faut pour répondre (un titre de film, un identifiant d'épisode, un style de musique…), **jamais ton nom, ton compte ou tes fichiers**. Comme pour toute connexion Internet, ces services voient ton adresse IP.

| Service | Pourquoi | Ce qui est envoyé |
|---|---|---|
| TMDB (The Movie Database) | Affiches, titres, résumés, notes, saisons et épisodes des films et séries (ceux de ton réseau, les films libres, ceux de tes services), dans ta langue ; les images viennent de ses serveurs | Le titre nettoyé et l'année, et la langue de ton téléphone ; jamais le fichier |
| Cinemeta et Kitsu (annuaires de Stremio) | Retrouver l'identifiant d'un film, d'un épisode ou d'un animé, pour ses sous-titres et ses génériques | Le titre nettoyé du fichier, jamais le fichier |
| OpenSubtitles (via Stremio) | Sous-titres | L'identifiant du film ou de l'épisode et la langue |
| TheIntroDB, AniSkip | Passer les génériques | L'identifiant de l'épisode |
| iptv-org, epgshare01 | Chaînes gratuites et guide des programmes | Ton pays (pour choisir les listes) |
| Ton fournisseur IPTV | Tes chaînes et films, si tu as ajouté un abonnement | Tes identifiants, à ton fournisseur seulement |
| Internet Archive, PeerTube (Sepia Search), Blender Studio, NASA+, chaînes publiques | Films libres et vidéos gratuites et légales | Ta recherche |
| Wikimedia Commons | Photos du mode Ambiance | Le thème choisi |
| Radio Browser, et les radios en ligne choisies (Radio France, SomaFM et quelques autres) | Radios du mode Ambiance | Le style de musique ou le nom cherché ; à la radio, rien d’autre que la demande d’écoute |
| Radio France (annonce publique du direct) | Titre du morceau sur les radios FIP et France Musique | L’identifiant de la radio écoutée |

## 5. Pack soutien

L'appli est gratuite et sans publicité. Le pack soutien, facultatif, est un achat unique géré par **Google Play** sur Android et par l'**App Store** (Apple) sur iPhone. L'éditeur ne voit jamais tes informations de paiement : Google ou Apple confirme seulement à l'appli que l'achat a été fait, et l'appli le retrouve auprès du même magasin après une réinstallation.

## 6. Noter l'appli, signaler un problème

« Noter l'appli » ouvre le formulaire d'avis de Google Play : ton avis est géré par Google. « Signaler un problème » ouvre ton application e-mail avec quelques informations techniques (modèle du téléphone et de la télé, version de l'appli, dernier message) : rien ne part tant que tu n'as pas envoyé l'e-mail toi-même. L'éditeur s'en sert seulement pour te répondre et corriger le problème.

## 7. Rapports de plantage

Si tu as accepté de partager des données de diagnostic avec Google, Android et Google Play peuvent transmettre à l'éditeur des rapports de plantage **anonymes** (modèle de téléphone, version d'Android, endroit du plantage) via la console Google Play. Ils servent uniquement à corriger les bugs.

## 8. Autorisations Android

L'appli demande : l'accès à Internet, à l'état du réseau et du Wi-Fi, et la réception des annonces du réseau local (pour trouver tes télés) ; le maintien en éveil et un service de lecture au premier plan (pour que la vidéo continue écran éteint) ; l'affichage de notifications (les commandes de lecture, sur ton accord). Tes photos, vidéos et morceaux ne sont lus que lorsque tu les choisis toi-même avec le sélecteur d'Android. L'appli n'accède ni à tes contacts, ni à ta position, ni à ton micro, ni à ton appareil photo.

## 9. Pourquoi ces données (bases légales)

| Usage | Base légale (RGPD) |
|---|---|
| Historique, favoris, réglages, appareils du réseau, sauvegardes | Fonctionnement de l'appli que tu as demandé (exécution du contrat) |
| Requêtes aux services en ligne (affiches, sous-titres, chaînes, radios, photos) | Fonctionnement de l'appli que tu as demandé (exécution du contrat) |
| Pack soutien | Exécution du contrat d'achat |
| E-mail « Signaler un problème » | Ta demande (exécution du contrat) |
| Rapports de plantage | Intérêt légitime à corriger les bugs |

## 10. Version iPhone

Sur iPhone, l'appli fait presque tout ce qu'elle fait sur Android, et suit les mêmes principes : pas de compte, pas de pub, pas de mesure d'audience, aucun serveur de l'éditeur. Ce qui change par rapport aux sections ci-dessus :

- **Ce qui reste sur ton iPhone** : les mêmes données que dans la section 1 (historique, favoris, chaînes, appareils du réseau, réglages, personnalisation). Les **mots de passe réseau** sont gardés dans le trousseau d'iOS, sur cet iPhone seulement. Les données des sites visités (cookies) restent dans le navigateur intégré. Comme pour toutes les applis, le reste peut faire partie de la sauvegarde iCloud ou sur ordinateur de ton iPhone, si tu l'as activée.
- **Réseau local** : iOS te demande l'autorisation d'accéder au réseau local, pour trouver tes télés (DLNA/UPnP et Google Cast) et tes serveurs multimédias. Tu peux la retirer dans *Réglages › Confidentialité et sécurité › Réseau local*. La bibliothèque Google Cast de Google est incluse (voir section 2) : d'après ce que Google déclare, elle collecte un identifiant de l'appareil, des données d'utilisation et de diagnostic, **non liés à ton identité et jamais utilisés pour te pister**, pour faire marcher Google Cast et l'améliorer.
- **Services en ligne** : ceux du tableau de la section 4 (affiches et fiches, sous-titres, génériques, chaînes et guide, films libres, photos et radios de l'Ambiance), avec les mêmes limites : jamais ton nom, ton compte ou tes fichiers. La liste des chaînes gratuites peut aussi venir d'une page publiée par l'éditeur sur GitHub Pages ; GitHub voit alors ton adresse IP.
- **Photos et vidéos** : lues seulement quand tu les choisis toi-même dans le sélecteur d'iOS ; l'appli n'a pas accès à toute ta photothèque.
- **Pack soutien** : l'achat passe par l'App Store (voir section 5).
- **Noter l'appli** passe par l'App Store (Apple) ; **signaler un problème** ouvre ton appli de mail, comme sur Android.
- **Rapports de plantage** : si tu as accepté de partager les données d'analyse avec les développeurs dans les réglages de l'iPhone, Apple peut transmettre à l'éditeur des rapports de plantage **anonymes**, utilisés seulement pour corriger les bugs.

## 11. Programme pour ordinateur (Tivicast pour PC)

Tivicast pour PC est un programme gratuit et libre (licence GPL-3.0) pour Windows, macOS et Linux. Il partage les films de ton ordinateur avec tes téléphones, les lit sur une télé ou sur l'ordinateur, et reprend tes chaînes, abonnements et disques réseau. Son code est public : [github.com/guillaumerollando/tivicast-desktop](https://github.com/guillaumerollando/tivicast-desktop). Mêmes principes que l'appli : **pas de compte, pas de publicité, pas de mesure d'audience, pas de rapport de plantage envoyé, aucun serveur de l'éditeur.**

**Ce qui reste sur ton ordinateur**, dans le dossier de données du programme (dossier « Tivicast » des données d'application de ton compte) : les dossiers que tu as choisis de partager et la liste de leurs vidéos ; les téléphones reliés et leurs clés ; l'historique de lecture (par profil) ; tes profils, favoris, réglages et choix sur les chaînes ; les fiches, affiches et images gardées pour marcher sans Internet ; les chaînes, abonnements et dossiers réseau reçus des téléphones ou ajoutés sur l'ordinateur ; les favoris et les cookies des sites ouverts dans le navigateur du programme ; un journal technique (`journal.txt`). Les adresses d'abonnement et les mots de passe des dossiers réseau sont dans des fichiers que seul ton compte d'utilisateur peut lire ; ils ne sont pas chiffrés : c'est l'accès à ta session qui les protège. Ils n'apparaissent jamais dans le journal. Les chaînes et sources reçues d'un téléphone sont effacées quand tu retires ce téléphone. Rien de tout cela n'est envoyé à l'éditeur ; tout disparaît si tu supprimes ce dossier.

**Ton réseau local :** le programme ne partage que les dossiers que tu as choisis, **en lecture seule**, et seulement avec les téléphones que tu as reliés toi-même (QR code ou code à taper). Les commandes passent par une connexion chiffrée ; la vidéo passe en HTTP simple sur le réseau de la maison (beaucoup de télés refusent autre chose), par un lien au hasard qui ne donne qu'un fichier et expire au bout de 12 h. Le programme s'annonce sur le réseau local (mDNS) pour que tes téléphones le trouvent, cherche tes télés (DLNA/UPnP, Google Cast) et se connecte directement à tes disques réseau (SMB) avec l'identifiant saisi. Ces échanges restent sur ton réseau local. Rien n'est ouvert sur le réseau avant ton premier dossier partagé ou ton premier téléphone relié. La fenêtre parle au programme par un canal local à ton compte, jamais par le réseau.

**Services en ligne**, interrogés directement par le programme, sans jamais dire qui tu es (ils voient ton adresse IP, comme pour toute connexion) :

| Service | Quand | Ce qui est envoyé |
|---|---|---|
| TMDB | Affiches, résumés, épisodes, âge conseillé des titres (s'il y a un profil enfant) ; catalogues des sources gratuites (Arte, Plex, ARD, ZDF) | Le titre deviné d'après le nom du fichier, l'année, la langue et le pays ; **jamais la vidéo ni le chemin du fichier** |
| Cinemeta et Kitsu (Stremio), OpenSubtitles (via Stremio) | Sous-titres, quand tu envoies une vidéo sans sous-titres dans ta langue sur la télé | Le titre deviné, puis l'identifiant du film ou de l'épisode, **le nom du fichier (sans son dossier) et sa taille**, pour trouver des sous-titres qui collent à ta version |
| TheIntroDB, Kitsu, AniSkip | Passer les génériques d'un épisode | L'identifiant de l'épisode, ou le titre d'un animé et la durée de l'épisode |
| Ton fournisseur IPTV, les sites de tes listes de chaînes | Tes chaînes, leurs logos et leur guide des programmes | Tes identifiants d'abonnement, à ton fournisseur seulement |
| Liste de chaînes gratuites publiée par l'éditeur sur GitHub Pages, epgshare01 | Si tu ajoutes les chaînes gratuites ; guide des programmes en dernier recours | Ton pays ou ta langue (dans l'adresse de la liste) ; GitHub héberge la liste et l'éditeur ne reçoit rien de ces demandes |
| Internet Archive, PeerTube (Blender Studio), et les sites que tu ouvres | Films libres ; pages des sites | Ta recherche, ou la page demandée |
| Wikimedia Commons, Radio Browser, les radios en ligne choisies, Radio France | Mode Ambiance (photos, radios, titre du morceau sur FIP et France Musique) | Le thème, le style de musique ou la radio choisie |
| GitHub (dernière version publiée) | Au plus une fois par jour, pour te prévenir qu'une nouvelle version existe ; rien n'est téléchargé, « Télécharger » ouvre seulement la page du programme sur rollandostudio.com | Le nom et le numéro de version du programme |
| GitHub (FFmpeg-Builds) | Seulement si ton système n'a pas de quoi fabriquer la vidéo de l'Ambiance, et **après ton accord** : téléchargement de FFmpeg, vérifié par son empreinte | Rien d'autre que la demande du fichier |

**Couper les demandes :** *Réglages › Affiches et résumés* désactivé, le programme ne demande plus rien à TMDB, ni aux services de sous-titres et de génériques ; il garde seulement ce que contiennent tes fichiers. Les chaînes, abonnements, sites et radios ne sont contactés que si tu les utilises.

**Le navigateur du programme** fonctionne comme celui de l'appli (section 3) : chaque site s'ouvre dans une fenêtre à part, les sites voient ton adresse IP et posent leurs cookies (gardés sur ton ordinateur), la recherche passe par DuckDuckGo, et le site n'a pas accès au reste du programme. Quand tu envoies une vidéo d'un site, le programme transmet à ce site, pour la lire, les mêmes informations qu'un navigateur (adresse de la page, cookies de ce site).

**Tes photos, ta musique** pour l'album et le mode Ambiance : le programme ne voit que les fichiers que tu choisis toi-même dans la fenêtre de choix de ton système, et les envoie seulement à ta télé.

**Pack soutien :** le programme ne vend rien. Il apprend seulement d'un téléphone relié que le pack a été acheté (voir section 5) ; il l'oublie quand plus aucun téléphone relié ne l'a.

**Signaler un problème** prépare un e-mail dans ton application de mail, avec la version du programme, le système, la langue, l'état du partage et du pare-feu, le nombre de dossiers, de vidéos et de téléphones, et l'emplacement du journal ; « Signaler ce site » y ajoute l'adresse de la page et ce que le navigateur y a trouvé. Rien ne part tant que tu n'as pas envoyé l'e-mail ; c'est toi qui décides d'y joindre le journal.

**Installation :** le programme se télécharge depuis les versions publiées sur GitHub, qui voit ton adresse IP comme tout site. Il ne demande pas de droits d'administrateur. Sous Windows, le pare-feu peut te demander d'autoriser le partage sur le réseau local.

**Bases légales :** les mêmes que pour l'appli (section 9) : le fonctionnement que tu as demandé (exécution du contrat), et ta demande pour l'e-mail de signalement.

## 12. Enfants

Tivicast s'adresse aux personnes de 13 ans et plus. Elle ne s'adresse pas aux enfants de moins de 13 ans et ne collecte pas sciemment leurs données.

## 13. Tes droits

Comme les données de l'appli restent sur ton téléphone (et celles du programme sur ton ordinateur), tu en as le contrôle direct : *Réglages › Effacer l'historique de lecture*, ou effacer les données de l'appli, ou la désinstaller ; sur l'ordinateur, retirer un téléphone ou supprimer le dossier de données du programme. L'éditeur ne détient aucune donnée sur toi, hormis les e-mails que tu lui envoies.

Conformément au RGPD, tu disposes d'un droit d'accès, de rectification, d'effacement, d'opposition et de limitation. Pour toute question : **[{{ site.confidentialite }}](mailto:{{ site.confidentialite }})**. Tu peux aussi adresser une réclamation à la **CNIL** ([cnil.fr](https://www.cnil.fr/fr/plaintes)).

## 14. Modifications

Cette politique peut évoluer avec l'appli (nouvelle fonction, nouveau service). La date en haut de page indique la dernière version.
