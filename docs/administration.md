# Administrer le serveur depuis Atlas (facultatif)

[← Retour à la page Atlas](../README.md#lessentiel)

Plus besoin d'ouvrir les tableaux de bord de Render ou d'Upstash pour surveiller votre serveur : la personne qui l'héberge l'administre directement dans l'application, avec une clé que seuls les administrateurs connaissent. Sans cette clé, rien ne change : le panneau reste fermé.

## Activer le panneau

1. Choisissez une clé d'administration : 16 caractères minimum, différente du mot de passe des joueurs.
2. Ajoutez-la au serveur dans la variable `ADMIN_SECRET_KEY` :
   - **Render** : onglet **Environment** du service, puis enregistrez. Render relance le serveur.
   - **Docker** : dans `docker-compose.yml`, retirez le `#` devant `ADMIN_SECRET_KEY`, mettez votre clé, puis lancez `docker compose up -d`.
3. Vérifiez : les logs du serveur affichent « Panneau d'administration : actif ».

## Ouvrir le panneau

Dans Atlas, connecté au serveur : **Paramètres**, **Serveur**, **Administration du serveur…**, puis saisissez la clé. Cochez *Mémoriser la clé sur ce PC* pour ne plus la retaper : elle est chiffrée avec votre compte Windows.

## Ce qu'il contient

| Onglet | À quoi il sert |
|---|---|
| **État** | Version, temps en ligne, mémoire, connexions et sessions du serveur ; Upstash OK ou KO, et son temps de réponse. Actualisé toutes les 5 secondes |
| **Sessions** | Chaque session en cours, ses canaux et ses membres ; fermer une session |
| **Connectés** | Tous les joueurs connectés ; expulser quelqu'un pour 5 minutes, 1 heure ou 24 heures |
| **Données** | Les clés Upstash, les sessions gardées, et une purge de ce qui ne sert plus, avec un aperçu avant de supprimer |
| **Annonce et redémarrage** | Un message en bandeau chez tous les joueurs ; un redémarrage propre du serveur |
| **Logs en direct** | Le journal du serveur en temps réel, coloré par gravité, filtrable et copiable |

## À savoir

- Le serveur doit être en version 1.20.0 ou plus récente (sur Render : *Manual Deploy*, puis *Deploy latest commit*).
- La clé est un mot de passe : ne la donnez qu'aux personnes qui administrent le serveur. Après 5 clés erronées, le panneau est bloqué 15 minutes ; le jeu, lui, reste ouvert.
- Préférez une adresse en `wss://` : en `ws://`, la clé circulerait en clair sur le réseau.
- Le redémarrage relance le serveur tout seul sur Render et Docker (environ une minute sur Render). Les joueurs sont coupés pendant ce temps, puis se reconnectent seuls.
- Une expulsion n'est pas un bannissement définitif : passé le délai, ou après un redémarrage du serveur, le joueur peut revenir.
- La purge ne touche jamais aux pseudos réservés ni aux sessions en cours.
