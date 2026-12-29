# Consignes pour Claude Code : Plan_Stock

Widget Grist qui affiche le plan du stock. Deux pages HTML autonomes, sans compilation ni dépendance à installer : `plan-stock.html` (le plan) et `formulaires.html` (réception et sortie de consommables). Usage : [README](README.md) ; fonctionnement : le commentaire en tête du `<script>` de `plan-stock.html`.

- Tout est en français : pages, commentaires, messages de commit.
- Une branche et une demande de fusion par sujet, sur Forgejo. Ne jamais pousser sur `main` : Lucien fusionne. Le dépôt GitHub n'est qu'une copie automatique : n'y rien pousser.
- **Fusionner peut changer la page en service** : Grist affiche celle de GitHub Pages (adresse dans le README), qui vient de cette copie.
- Pour vérifier un changement, ouvrir `plan-stock.html` dans un navigateur : hors de Grist, il passe en mode démo, avec des données fictives. N'écrire aucune donnée réelle du stock dans le dépôt.

## Claude Code sur le serveur

Une copie de ce dépôt est sur le serveur de Lucien, dans le conteneur `claude-code` (Debian 13) : `/home/claude/projets/Plan_Stock`. Claude Code peut y travailler quand les PC sont éteints.

- **Ouvrir une session.** Appli de bureau : connexion SSH au conteneur, puis ce dossier. claude.ai/code ou téléphone : `claude-code`, par Remote Control. Une session Claude qui a l'outil `start_remote_control` peut aussi en démarrer une, dans `/home/claude/projets` ; Lucien l'autorise sur une carte.
- **Avant de commencer** : `projets` met les copies à jour depuis la forge. Un dossier resté sur une autre branche que `main`, ou avec des changements non validés, sert peut-être à une autre session : prendre une copie à part, avec `git worktree add ~/travaux/Plan_Stock-<sujet> -b claude/<sujet> origin/main`.
- **La forge** : `git push` et `curl -n` (pour l'API) y ont déjà leur identifiant, celui du compte `claude`. Ce compte ne peut ni pousser ni fusionner sur `main` : ouvrir une demande de fusion, Lucien fusionne.
- **Ce qui s'y essaie** : les deux pages, en mode démo ; pas le widget dans Grist. Le conteneur n'a pas d'écran : pour voir une page, il faut un navigateur sans fenêtre, comme Chromium avec `--headless`.
