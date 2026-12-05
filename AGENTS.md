# Pages légales — rollandostudio.com

Pages publiques des jeux et applis de Rollando Studio : présentation et **pages légales** exigées par les stores
(politique de confidentialité, conditions d'utilisation).

**Publication (depuis le 2026-12-05)** : les pages sont servies sur **https://rollandostudio.com/<appli>/…**, chez
Clever Cloud. Elles sont rendues à partir du **dernier commit** de ce dépôt par l'outil de publication des sites
statiques du studio (`~/Dev/sites-statiques`, voir son `LISEZ-MOI.md`). **Pousser `main` ici (avec l'accord de
Guillaume) met en ligne** : un crochet `pre-push` lance la publication, en ligne ~1 min après (journal
`~/Dev/sites-statiques/publication.log`).
L'ancienne adresse https://guillaumerollando.github.io/ (GitHub Pages) existe encore mais n'est plus la référence :
elle doit à terme rediriger vers rollandostudio.com.

⚠️ Dépôt **public** : rien de privé ici (pas de code de jeu, pas de secret, pas de note interne).

## Organisation
- `_config.yml` : éditeur, adresses (`contact` pour le pied de page et les conditions, `confidentialite` pour les pages de confidentialité, `support` pour les problèmes), pays — **une seule source**, reprise par toutes les pages (`{{ site.contact }}`, `{{ site.editeur }}`) — jamais le nom de Guillaume : tout est au nom de Rollando Studio (2026-11-27)
- `_layouts/default.html` + `assets/style.css` : la mise en page commune (clair / sombre, lisible sur téléphone)
- `index.md` : la liste des jeux et applis
- `<appli>/` : un dossier par appli : `index.md` (présentation), `confidentialite.md` + `privacy.md`, `conditions.md` + `terms.md`
- URL sans extension : `/<appli>/confidentialite`, `/<appli>/privacy` (c'est celle qu'on donne à la Play Console)

## Ajouter une appli
Suivre le skill `pages-legales` de l'Atelier (`~/Dev/Atelier/skills/pages-legales/SKILL.md`) : partir des modèles,
les remplir d'après ce que fait **vraiment** l'appli (lire son code), ajouter une ligne dans `index.md`.

## Règles
- Toute modification d'une page légale = changer sa date « Dernière mise à jour » (FR et EN ensemble)
- Français et anglais toujours tenus en parallèle (mêmes sections, même contenu)
- Une promesse faite dans une page (bouton « Confidentialité », « Restaurer mes achats »…) doit exister dans l'appli
