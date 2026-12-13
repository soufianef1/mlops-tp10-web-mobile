# TP10 - Bilan

Parcours mobile : React Native
Appareil : navigateur (Expo web, port 8081). Telephone et emulateur non utilises.
Adresse Wi-Fi du poste (etape 3) : 172.20.10.2 (l'API repond sur http://172.20.10.2:8000/health).

## Contrat (etape 3)

| Champ envoye | Type | Bornes | Champ renvoye | Type |
|--------------|------|--------|---------------|------|
| montant | float | > 0 et <= 1 000 000 | fraude | bool |
| anciennete | int | 0 a 600 | probabilite | float |
| freq_24h | int | 0 a 500 | version_modele | str |
| nuit | int | 0 ou 1 | id_requete | str |

Codes : 200 OK, 401 cle absente ou invalide, 422 donnee hors bornes ou champ inconnu, 429 trop de requetes.
En-tete : X-API-Key. Corps supplementaire refuse (extra = forbid).

## Flask et Django (etapes 4 a 9)

| Test | Flask v1 | Flask v2 | Django |
|---------------------------|----------|----------|--------|
| Mme Benali | (version 1 remplacee par la version 2, resultat attendu du sujet : 0.8899) | Fraude probable : probabilite 0.8899 | Fraude probable : probabilite 0,8899 - modele 1.0.0, reference 2445fa25 (conteneur) |
| montant = -5 | (version 1 : le sujet annonce Transaction normale : probabilite 0.0011) | Valeur hors bornes : montant | Assurez-vous que cette valeur est superieure ou egale a 0.01. (formulaire, aucun appel API) |
| API arretee | (sans objet) | (sans objet) | Service de prediction indisponible, reessayez plus tard. |

Autres dossiers Django :
- (250, 84, 1, jour) : Transaction normale : probabilite 0,0 - modele 1.0.0, reference 413282e4
- (12000, 2, 15, nuit) : Fraude probable : probabilite 1,0 - modele 1.0.0, reference 4fa68377

Compte d'administration : utilisateur `prof` (mot de passe choisi localement, base db.sqlite3 non versionnee).

## Plan de tests (etape 17)

| # | Test | Message attendu | Obtenu | Capture |
|---|-----------------------|-----------------------------------------|--------|---------|
| 1 | Mme Benali | verdict, 0.8899, version, reference | Ecran Expo : Fraude probable, probabilite 0.8899, modele 1.0.0, ref. 781b45b6 | a photographier |
| 2 | montant = -5 | Donnees saisies invalides. | Ecran Expo : Donnees saisies invalides. | a photographier |
| 3 | mauvaise cle | Application non autorisee. | Application non autorisee. | a faire a l'ecran |
| 4 | conteneur arrete | Pas de connexion / Service indisponible | Django : Service de prediction indisponible, reessayez plus tard. Service : Pas de connexion au service. | a faire a l'ecran |
| 5 | API muette | Le service ne repond pas, reessayez. | Le service ne repond pas, reessayez. (3017 ms) | a faire a l'ecran |
| 6 | sans CORS (web) | Pas de connexion au service. | conteneur sans ORIGINES_WEB : origines AUCUNE, OPTIONS 400, les trois pages REFUSEES | a faire dans le navigateur |
| 7 | Django, montant -5 | refuse, aucune ligne dans le journal | formulaire refuse, aucun appel | a faire |
| 8 | mode avion (tel.) | Pas de connexion au service. | non fait (pas de telephone) | |

## Trace (etape 16)

Reference application (ecran Expo) : 781b45b6
Reference couche service : 446b19b1
Reference Django via le conteneur : 2445fa25
Prediction conteneur directe : 93898480 puis a281de48 apres remise en route
Journal : docker logs fraude-tp10
  origines web autorisees (CORS) : ['http://localhost:8081', 'http://localhost:8082']
  prediction id=93898480 version=1.0.0 proba=0.8899 duree_ms=34.5

## Modele

Le zip du TP09 (mlops-tp9-api-main.zip) ne contient pas models/model.pkl (ignore par Git).
Le fichier copie est tp2-mlflow/models/model.pkl : foret 300 arbres, profondeur 12.
Mme Benali (1800, 30, 4, 1) -> 0.8899, verifie hors API puis via l'API.
