---
layout: default
lang: fr
title: Politique de confidentialité — Universal LED Strip Remote
app: Universal LED Strip Remote
app_url: /led-strip-remote/
autre_langue: /led-strip-remote/privacy
autre_langue_nom: English
---

# Politique de confidentialité de Universal LED Strip Remote

<p class="maj">Dernière mise à jour : 22 décembre 2026</p>

Universal LED Strip Remote (« Télécommande Ruban LED » en français) est une appli pour Android et iPhone qui pilote les rubans LED et les lumières connectées. Elle est éditée par **{{ site.editeur }}** ({{ site.pays }}). Le responsable du traitement des données est **{{ site.editeur }}**, joignable à l'adresse **[{{ site.confidentialite }}](mailto:{{ site.confidentialite }})**.

**En résumé :** pas de compte, pas de pub, pas de statistiques, pas de serveur. Rien n'est envoyé à l'éditeur : tout ce que tu enregistres reste sur ton téléphone, et dans sa sauvegarde si tu l'as activée. L'appli ne parle qu'à tes lumières : en Bluetooth, sur ton Wi-Fi local ou en infrarouge.

## 1. Ce qui reste sur ton téléphone

L'appli enregistre **uniquement sur ton appareil** :

- les lumières que tu ajoutes : le nom que tu leur donnes, leur type, l'adresse Bluetooth ou réseau local de leur contrôleur, les codes de leur télécommande infrarouge ;
- tes pièces, et quelles lumières sont dans chaque pièce ;
- tes ambiances et tes motifs ;
- tes horaires ;
- ta position approximative, arrondie à une dizaine de kilomètres, si tu règles un horaire au lever ou au coucher du soleil ;
- le dernier état envoyé à chaque lumière (allumée ou éteinte, couleur, effet), car beaucoup de contrôleurs ne le renvoient pas ;
- la clé d'accès donnée par certaines lumières quand tu appuies sur leur bouton (pont Hue, Nanoleaf).

Ces données ne sont **jamais envoyées** à l'éditeur ni à un serveur. Sur Android, si la sauvegarde du téléphone est activée, Google en garde une copie dans ton compte Google (tes lumières, pièces, ambiances, horaires et clés d'accès), pour les remettre sur ton prochain téléphone. Tu peux la couper ou l'effacer dans les réglages d'Android. Cette sauvegarde est gérée par Google, et l'éditeur n'y a jamais accès. Sur iPhone, elles peuvent faire partie de la sauvegarde de ton iPhone (iCloud ou ordinateur) si tu l'as activée. Cette sauvegarde est gérée par Apple, et l'éditeur n'y a jamais accès. Les données du téléphone sont supprimées quand tu désinstalles l'appli, ou quand tu effaces ses données dans les réglages d'Android.

## 2. Bluetooth

L'appli cherche les contrôleurs autour de toi quand tu ajoutes une lumière, puis s'y connecte pour envoyer tes commandes. Elle lit seulement le nom et l'adresse des appareils Bluetooth à portée, pour reconnaître les contrôleurs. Elle **ne se sert pas du Bluetooth pour te localiser**.

## 3. Wi-Fi local

Pour reconnaître les lumières Wi-Fi, l'appli envoie de courts messages de découverte **sur ton réseau local**. Elle écoute leurs réponses : nom, modèle et adresse locale. Ensuite, elle pilote ces lumières directement sur ton réseau. Ces échanges ne sortent jamais de ton réseau : rien ne passe par Internet.

## 4. Mettre une lumière neuve sur ton Wi-Fi (Android)

Une lumière Wi-Fi neuve crée son propre petit réseau. Pour la trouver, l'appli regarde les réseaux Wi-Fi autour de toi. Android exige pour cela l'autorisation de localisation, même sur les versions récentes. L'appli ne la demande qu'à ce moment-là et, pour cela, **ne lit pas ta position**.

Tu donnes ensuite le nom et le mot de passe de ton Wi-Fi. Tu peux les taper, scanner le QR code de ta box, ou choisir une image de ce QR code. L'appli les envoie **seulement à la lumière**, par son petit réseau, et ne les enregistre pas. Sur la version Google Play, le scan du QR code passe par le lecteur de Google, qui ne donne à l'appli que le texte du code. L'appli ne reçoit ni l'image de l'appareil photo ni tes autres photos. Sur la version libre (F-Droid), le lecteur est intégré à l'appli et l'image reste sur ton téléphone.

## 5. Infrarouge (Android)

Si ton téléphone a un émetteur infrarouge, l'appli s'en sert pour envoyer les signaux de télécommande à tes rubans. Aucune donnée n'est reçue par ce biais. Aucun iPhone n'a d'émetteur infrarouge.

## 6. Signaler un problème

Si tu touches « Signaler un problème » ou secoues le téléphone, l'appli prépare un mail que **tu envoies toi-même** depuis ton appli de mail. Ce mail contient :

- la version de l'appli et du système ;
- le modèle du téléphone, la langue et l'écran ouvert ;
- le nombre et le type de tes lumières, l'état du Bluetooth ;
- les noms des appareils Bluetooth vus à la dernière recherche et, pour ceux qui n'ont pas de nom, leur type et le code de leur fabricant (jamais leur adresse) ;
- ta réponse à la question « Comment commandes-tu ce ruban d'habitude ? », si l'appli n'a rien trouvé.

Ces informations servent seulement à corriger le problème. Le mail ne part que si tu l'envoies. Il est conservé le temps de te répondre.

## 7. Raccourcis et widget

L'appli accepte des liens, par exemple pour allumer une pièce. Une appli de raccourcis ou d'automatisation peut les ouvrir sur ton téléphone. Sur Android, le widget « Pièces » utilise ces mêmes liens. Ces liens ne font qu'allumer ou éteindre tes lumières : ils ne donnent accès à aucune donnée.

## 8. Avis et rapports de plantage

Sur la version Google Play, l'appli peut te proposer de laisser un avis, au plus 3 fois. Elle passe pour cela par la fenêtre officielle de Google Play, et l'appli ne voit pas ta note. Si tu as accepté de partager des données de diagnostic avec Google ou Apple, ils peuvent transmettre à l'éditeur des rapports de plantage **anonymes** : modèle de téléphone, version du système, endroit du plantage. Ces rapports servent uniquement à corriger les bugs.

## 9. Autorisations

- **Android** : l'appli demande le Bluetooth, pour chercher et piloter les lumières. Elle demande aussi la localisation, seulement pour voir les réseaux Wi-Fi des lumières neuves (et pour le Bluetooth sur Android 11 et plus ancien), sans l'utiliser pour te localiser. Si tu règles un horaire au lever ou au coucher du soleil, elle lit **une seule fois** ta position approximative, pour calculer l'heure du soleil chez toi ; cette position reste sur ton téléphone. Elle utilise aussi l'état du Wi-Fi, la réception des messages du réseau local, l'accès au réseau, l'émetteur infrarouge et la vibration (retour au toucher).
- **iPhone** : l'appli demande le Bluetooth et l'accès au réseau local, pour trouver et piloter tes lumières.

Elle n'accède ni à tes contacts, ni à ton micro, ni à tes fichiers, ni à tes photos (sauf l'image du QR code que tu choisis toi-même).

## 10. Pourquoi ces données (bases légales)

| Usage | Base légale (RGPD) |
|---|---|
| Lumières, pièces, ambiances, recherche Bluetooth et Wi-Fi local, réglage du Wi-Fi d'une lumière neuve | Fonctionnement de l'appli que tu as demandé (exécution du contrat) |
| Mail « Signaler un problème » | Ta demande (exécution du contrat) |
| Rapports de plantage | Intérêt légitime à corriger les bugs |

## 11. Enfants

L'appli s'adresse aux personnes de 13 ans et plus. Elle ne collecte aucune donnée, et donc aucune donnée d'enfant.

## 12. Tes droits

Comme les données restent sur ton téléphone, tu en as le contrôle direct. Pour les effacer, tu peux supprimer une lumière ou une pièce (appui long), désinstaller l'appli ou effacer ses données. La copie gardée par Google s'efface dans les réglages de sauvegarde d'Android.

Conformément au RGPD, tu disposes d'un droit d'accès, de rectification, d'effacement, d'opposition et de limitation. Pour toute question : **[{{ site.confidentialite }}](mailto:{{ site.confidentialite }})**. Tu peux aussi adresser une réclamation à la **CNIL** ([cnil.fr](https://www.cnil.fr/fr/plaintes)).

## 13. Modifications

Cette politique peut évoluer avec l'appli. La date en haut de page indique la dernière version. En cas de changement important, l'appli te le signalera.
