Studio Live — fichiers de versions (app compilée, pas de code source).

- `latest.json` : version actuelle (lue par l'app 1.0.0+ et la notif Discord)
- `version.json` : passerelle pour les anciennes apps 2.7.x
- `archive/2.7.9/` : dernière version 2.7.x gardée en secours (non proposée aux mises à jour)
- `beta.json` + `beta/` : canal de TEST (lu uniquement par les versions de test, jamais par les utilisateurs)
- `jeux.json` + `jeux/` : jeux à part (programmes natifs) que le Studio télécharge à la demande, ex. Sky Rush
