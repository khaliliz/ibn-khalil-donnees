# Données de l'appli Ibn Khalil

Ouvrages de tafsir téléchargés à la demande par l'appli, pour la lecture hors connexion.

- `manifeste.json` : liste des ouvrages, tailles et nombre de versets commentés par sourate.
- `<ouvrage>/<sourate>.json.gz` (gzip) : `{ "t": [textes], "i": [index du texte pour chaque verset, -1 si aucun], "l": [versets cités par chaque texte, « 2:255 » ou « 2:1-5 »] }`.

Ouvrages : Al-Mukhtasar (français), As-Sa'di, Ibn Kathir, Al-Shanqiti (Adwa' al-Bayan), Al-Qurtubi, At-Tabari.

Source des textes : Quranic Universal Library (Tarteel), via le dépôt spa5k/tafsir_api.
Les droits de diffusion sont en cours de vérification auprès des ayants droit.
