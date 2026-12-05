---
layout: default
lang: fr
title: Politique de confidentialité — Kipo
app: Kipo
app_url: /kipo/
autre_langue: /kipo/privacy
autre_langue_nom: English
---

# Politique de confidentialité de Kipo

<p class="maj">Dernière mise à jour : 5 décembre 2026</p>

Kipo est une application Android et iOS pour organiser des événements et discuter en groupe, publiée par **{{ site.editeur }}** ({{ site.pays }}). Le responsable du traitement est **{{ site.editeur }}**, joignable à **[{{ site.confidentialite }}](mailto:{{ site.confidentialite }})**.

**En bref :** il faut un compte (e-mail, Google ou Apple). Tes messages et les photos de tes albums sont chiffrés de bout en bout : nous ne pouvons pas les voir. Les messages sont effacés de nos serveurs au bout de 7 jours. Kipo ne touche jamais à ton argent, ne lit ton agenda que si tu le demandes (et n'en garde que les horaires), et ne partage tes disponibilités que si tu l'actives. Pas de publicité, pas d'analyse de ton usage, pas de vente de données. Tu peux supprimer ton compte à tout moment depuis l'appli ou sur [kipo-app.fr/delete-account](https://kipo-app.fr/delete-account).

## 1. Les données de ton compte

- **Identité :** adresse e-mail, nom et prénom, photo de profil (facultative). Ton e-mail n'est jamais montré aux autres utilisateurs.
- **Connexion :** mot de passe (stocké haché dans notre base, jamais en clair) ou identifiant Google / Apple ; un code à 6 chiffres envoyé par e-mail confirme ton adresse et sert en cas de mot de passe oublié.
- **Ta vie dans l'appli :** événements créés ou rejoints, réponses d'invitation, groupes, favoris, personnes rencontrées par QR code, utilisateurs que tu as bloqués, signalements que tu as faits.
- **Appareil :** jeton de notification (pour t'envoyer les alertes), adresse IP et type d'appareil dans les journaux techniques du serveur.

## 2. Tes messages, tes médias et les albums

- Les messages (texte, vocaux, photos, vidéos) et les **photos des albums d'événement** sont **chiffrés sur ton téléphone** avant l'envoi (AES-256-GCM, clés échangées entre les membres). Nous stockons seulement des données illisibles pour nous.
- **Les messages sont effacés de nos serveurs au plus tard 7 jours après l'envoi.** Les photos d'un album restent tant que l'événement existe (voir « Combien de temps »). Les messages que tu *enregistres* et les albums que tu gardes en *souvenir* restent uniquement sur ton téléphone.
- Ta clé de chiffrement privée est sauvegardée dans le coffre de ton téléphone (Google Block Store sur Android, trousseau iCloud sur iPhone), chiffré par Google ou Apple avec le verrouillage de ton écran : ni eux ni nous ne pouvons la lire. Pour un compte e-mail, une copie de secours chiffrée par ton mot de passe est aussi gardée sur nos serveurs (nous ne pouvons pas la lire). Si ta clé est perdue, les téléphones des autres membres te renvoient automatiquement les clés des conversations que vous partagez.
- Les sauvegardes automatiques Android sont désactivées pour Kipo.

## 3. Organiser ensemble : dépenses, cagnotte, date

- **Dépenses partagées et cagnottes :** Kipo tient les comptes, mais **aucun argent ne passe par l'appli**. Nous enregistrons ce que les participants saisissent : intitulé et montant des dépenses, qui a payé, entre qui elles sont partagées, remboursements notés, cagnottes (titre, montant conseillé, objectif) et engagements de chacun (montant, « virement fait », « reçu »). Ces données ne sont **pas** chiffrées de bout en bout : elles sont visibles des participants de l'événement et stockées sur nos serveurs comme les événements.
- **Tes moyens de remboursement** (facultatifs : nom du titulaire, IBAN, numéro de téléphone pour Wero, lien de paiement) : tu les renseignes dans ton profil. Ils ne sont montrés qu'aux participants d'un événement **à qui tu dois de l'argent** ou qui participent **à ta cagnotte**, pour qu'ils puissent te faire un virement. Jamais ailleurs, jamais à des tiers. Tu peux les effacer à tout moment.
- **Sondage de date :** les dates proposées et les réponses de chacun (dispo, peut-être), visibles des participants.
- **Relance de cagnotte :** celui qui collecte peut envoyer une notification à ceux qui n'ont pas encore payé, au plus une fois tous les 3 jours.
- **Récapitulatif « Activité » (la cloche) :** il est calculé à partir des données ci-dessus quand tu l'ouvres ; rien de plus n'est enregistré.

## 4. Disponibilités partagées et agenda

- **Désactivé par défaut.** Si tu l'actives, tu choisis qui voit tes disponibilités : tes favoris, ou ton réseau Kipo (personnes de tes groupes, de tes événements et avec qui tu as discuté). Un utilisateur bloqué ne les voit jamais.
- **Seuls des créneaux « occupé » sont partagés**, jamais ce que tu fais, ni où, ni avec qui. Ils viennent des événements Kipo où tu vas et des créneaux que tu ajoutes à la main (sans titre).
- **Import de l'agenda du téléphone (facultatif) :** si tu l'actives, Kipo lit ton agenda **sur ton téléphone, en lecture seule** (il ne peut rien y écrire). Seuls les **horaires de début et de fin** des rendez-vous des 31 prochains jours sont envoyés : jamais le titre, le lieu, les notes ni les invités. Les journées entières et les rendez-vous marqués « disponible » sont ignorés. Ces horaires sont remplacés à chaque synchronisation et **effacés dès que tu désactives l'import**.
- Dans un sondage de date, les participants voient seulement combien de personnes sont occupées à chaque date, pas lesquelles.

## 5. Signalement et blocage

Tu peux bloquer un utilisateur (il ne peut plus t'écrire en message privé ni voir tes disponibilités) ou le signaler. Un signalement contient le motif, ton commentaire éventuel et, si tu choisis de les joindre, quelques messages que tu as déchiffrés toi-même. Il est examiné par l'éditeur et n'est pas communiqué à la personne signalée. Nous pouvons suspendre ou supprimer un compte qui enfreint les [conditions](conditions).

## 6. Qui traite tes données (sous-traitants)

| Prestataire | Rôle | Données |
|---|---|---|
| **Clever Cloud** (entreprise française, serveurs en France — zone Paris) | Hébergement du serveur de l'application, de la base de données (sauvegarde quotidienne) et des fichiers | Compte, événements, groupes, messages chiffrés, photos de profil, médias et albums chiffrés, comptes et cagnottes, moyens de remboursement, disponibilités ; adresse IP et journaux techniques |
| **Brevo** (entreprise française) | Envoi des e-mails de l'application (code de confirmation, mot de passe oublié) | Ton adresse e-mail et le contenu de ces e-mails |
| **Google Firebase Cloud Messaging** / **Apple Push** | Envoi des notifications | Jeton de notification, texte générique de l'alerte (jamais le contenu d'un message) |
| **Google / Apple** | Connexion « Se connecter avec… » (facultative) ; coffre du téléphone pour ta clé de chiffrement | Identifiant et e-mail du compte choisi ; clé chiffrée, illisible pour eux |
| **event-to-calendar.com** | Bouton « Ajouter au calendrier » (facultatif) | Titre, description et lieu de l'événement que tu ajoutes |

Certains de ces prestataires peuvent traiter des données hors de l'Union européenne, avec des garanties contractuelles (clauses types de la Commission européenne). Nous ne vendons aucune donnée et n'affichons aucune publicité.

## 7. Autorisations Android / iOS

- **Appareil photo, micro :** prendre une photo, envoyer un message vocal, scanner un QR code.
- **Photos et vidéos :** tu choisis les images à envoyer avec le sélecteur du téléphone (Kipo ne parcourt pas ta galerie) ; enregistrer un média reçu dans ta galerie (écriture seule).
- **Agenda (facultatif, lecture seule) :** seulement si tu actives l'import de ton agenda dans « Mes disponibilités ».
- **Notifications :** être prévenu d'un message, d'une invitation, d'une annonce, d'une cagnotte ou d'un sondage de date.

Aucune de ces autorisations n'est utilisée en arrière-plan à d'autres fins. Kipo n'accède ni à tes contacts, ni à ta position, ni à tes SMS.

## 8. Pourquoi ces données (bases légales)

| Usage | Base légale (RGPD) |
|---|---|
| Compte, événements, groupes, messages, albums | Exécution du service que tu as demandé (contrat) |
| Dépenses, cagnottes, sondages de date, moyens de remboursement | Exécution du contrat (outils que tu choisis d'utiliser) |
| Disponibilités partagées, import de l'agenda | Ton choix, que tu peux retirer à tout moment (consentement) |
| Notifications | Exécution du contrat ; tu peux les couper dans ton téléphone |
| Journaux techniques, sécurité, lutte contre les abus, signalements | Intérêt légitime de l'éditeur à protéger la plateforme et ses utilisateurs |
| Ajout au calendrier | Ton choix à chaque utilisation (consentement) |
| Obligations légales (réquisition judiciaire) | Obligation légale |

## 9. Combien de temps

| Donnée | Durée |
|---|---|
| Messages et médias envoyés | 7 jours maximum sur nos serveurs |
| Événements, avec leurs albums, dépenses, cagnottes et sondages | Supprimés 7 jours après leur fin ; jusqu'à 60 jours si des comptes restent à solder. Les « Souvenirs » restent seulement sur ton téléphone |
| Moyens de remboursement | Jusqu'à ce que tu les effaces, ou à la suppression du compte |
| Disponibilités | Réglage et créneaux : jusqu'à ce que tu les retires ; agenda importé : remplacé à chaque synchronisation, effacé à la désactivation |
| Compte et profil | Jusqu'à la suppression du compte |
| Journaux techniques | Selon l'hébergeur (quelques semaines au plus) |
| Signalements | Le temps nécessaire à la sécurité de la plateforme |

## 10. Supprimer ton compte

*Profil › Modifier mon profil › Supprimer mon compte*, ou la page [kipo-app.fr/delete-account](https://kipo-app.fr/delete-account) si tu n'as plus l'application. Ton accès, ton nom, ton e-mail, ta photo, tes clés, tes moyens de remboursement, tes disponibilités, tes réponses aux sondages de date et tes liens avec les groupes et événements sont effacés. Les dépenses et cagnottes auxquelles tu as participé restent, sans ton nom, pour que les autres puissent solder leurs comptes ; les photos que tu as ajoutées à un album restent, chiffrées, jusqu'à la suppression de l'événement. Le détail de ce qui peut subsister est sur cette page.

## 11. Âge minimum

Kipo est réservé aux personnes de **15 ans et plus**. Si tu penses qu'un enfant plus jeune a un compte, écris-nous : nous le supprimerons.

## 12. Tes droits

Tu peux accéder à tes données, les corriger, les effacer, les récupérer, limiter ou t'opposer à leur traitement, en écrivant à [{{ site.confidentialite }}](mailto:{{ site.confidentialite }}). Nous répondons sous un mois. Tu peux aussi déposer une réclamation auprès de la **CNIL** ([cnil.fr](https://www.cnil.fr)).

## 13. Modifications

Si cette politique change, la date ci-dessus change et, pour un changement important, l'application t'en informe.
