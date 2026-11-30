# MED-101

## Tests unitaires lancés
- `fr.tilleuls.mediatheque.emprunt.ServiceEmpruntTest` : **9 tests** (6 verts, 3 rouges)
- `fr.tilleuls.mediatheque.penalite.CalculateurPenalitesTest` : **5 tests** (5 verts)
- `fr.tilleuls.mediatheque.penalite.GrilleTarifaireTest` : **2 tests** (2 verts)
- `fr.tilleuls.mediatheque.relance.LettreRelanceTest` : **1 test** (1 vert)

## Tests d'intégration

- Les tests ne s'executent pas car les classes portent annotation `@EnabledIfEnvironmentVariable(named = "MEDIATHEQUE_DB_URL", matches = ".+")`
et JUnit les désactives car pas de postgreSQL

# MED-102 - CI

## Erreur trouvé dans le repo

- `GrilleTarifaireTest` échouait avec `IllegalStateException: Configuration introuvable dans le classpath : /penalites.properties` car le fichier `Penalites.properties` avait une majuscule ce que tolère windows mais le core ubuntu utiliser dans la ci le rejette.

# MED-103

## Tableau

| L'emprunt a lieu le… | Date de retour calculée par le service | Date attendue par le test | Vert ou rouge ? |
|---|---|---|---|
| jeudi 26 novembre 2026 | jeudi 17 décembre 2026 | jeudi 17 décembre 2026 | Vert |
| lundi 23 novembre 2026 | mardi 15 décembre 2026 | lundi 14 décembre 2026 | Rouge |

## Ajouter Clock fix bug du lundi

## Ajouter la dépendance Clock

- Injecté clock et surcharger constructeur pour en avoir un dédier au test
- Supprimer les LocalDate.now() dans les test  et fixé une date fix en dur
- Ajouter le test un_livre_emprunte_un_lundi_est_reporte_au_mardi() avec une horloge figé comme les autres test

# MED-104

## VRAI SQL

- Un postgres est préférable à une base en mémoire car elle ne posséde pas gestion des contraintes transactionnel de POStgre
