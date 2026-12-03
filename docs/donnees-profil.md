# Profil des données

> Fichier généré par `medsql profile` sur la base réelle. Ne pas éditer à la main.

Généré le 2026-12-03 03:15 UTC, BDPM téléchargée le 2026-12-03T03:15:57+00:00.

## Volumétrie et complétude

| Table | Lignes | Colonnes avec valeurs manquantes (part de NULL) |
|---|---:|---|
| `medicaments` | 15 884 | `statut_bdm` 86 %, `numero_autorisation_europeenne` 85 % |
| `medicament_voies` | 19 588 | — |
| `presentations` | 20 964 | `taux_remboursement` 35 %, `prix_euros` 35 %, `prix_ttc_euros` 35 %, `honoraires_euros` 35 %, `indications_remboursement` 96 % |
| `compositions` | 32 379 | `dosage` 9 %, `reference_dosage` 9 % |
| `groupes_generiques` | 10 702 | — |
| `avis_smr` | 15 620 | — |
| `avis_asmr` | 10 164 | — |
| `conditions_prescription` | 28 616 | — |
| `disponibilites` | 725 | `cip13` 95 %, `date_remise_disposition` 84 % |
| `mitm` | 7 855 | — |
| `informations_importantes` | 0 | — |
| `liens_avis_ct` | 10 516 | — |

## Plages de dates

| Colonne | Min | Max |
|---|---|---|
| `medicaments.date_amm` | 1974-03-11 | 2026-08-03 |
| `presentations.date_declaration` | 1910-01-19 | 2924-11-29 |
| `avis_smr.date_avis` | 2002-12-18 | 2026-11-18 |
| `avis_asmr.date_avis` | 2002-12-18 | 2026-11-18 |
| `disponibilites.date_debut` | 2011-11-17 | 2027-07-01 |
| `disponibilites.date_mise_a_jour` | 2021-05-19 | 2026-11-02 |
| `disponibilites.date_remise_disposition` | 2025-10-06 | 2026-10-23 |
| `informations_importantes.date_debut` | — | — |
| `informations_importantes.date_fin` | — | — |

## Valeurs les plus fréquentes

### `medicaments.etat_commercialisation` (2 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| Commercialisée | 13 631 |
| Non commercialisée | 2 253 |

### `medicaments.statut_amm` (5 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| Autorisation active | 14 881 |
| Autorisation abrogée | 759 |
| Autorisation archivée | 230 |
| Autorisation retirée | 10 |
| Autorisation suspendue | 4 |

### `medicaments.type_procedure_amm` (8 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| Procédure nationale | 6 999 |
| Procédure décentralisée | 3 402 |
| Procédure centralisée | 2 395 |
| Procédure de reconnaissance mutuelle | 1 510 |
| Enreg homéo (Proc. Nat.) | 1 279 |
| Autorisation d'importation parallèle | 241 |
| Enreg phyto (Proc. Nat.) | 53 |
| Enreg phyto (Proc. Dec.) | 5 |

### `medicaments.statut_bdm` (2 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| NULL | 13 633 |
| Warning disponibilité | 2 234 |
| Alerte | 17 |

### `medicaments.forme_pharmaceutique` (369 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| comprimé pelliculé | 2 929 |
| solution injectable | 1 337 |
| comprimé | 1 290 |
| gélule | 1 099 |
| comprimé et solution(s) et granules et poudre et pommade | 1 059 |
| comprimé pelliculé sécable | 673 |
| comprimé sécable | 661 |
| solution à diluer pour perfusion | 272 |

### `medicament_voies.voie` (68 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| orale | 10 682 |
| intraveineuse | 2 113 |
| cutanée | 1 668 |
| sublinguale | 1 487 |
| sous-cutanée | 1 023 |
| intramusculaire | 604 |
| ophtalmique | 307 |
| inhalée | 301 |

### `presentations.taux_remboursement` (5 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| 65 | 10 903 |
| NULL | 7 255 |
| 100 | 1 275 |
| 30 | 1 160 |
| 15 | 367 |
| 35 | 4 |

### `presentations.statut_administratif` (2 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| Présentation active | 20 874 |
| Présentation abrogée | 90 |

### `compositions.nature_composant` (2 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| SA | 26 853 |
| FT | 5 526 |

### `groupes_generiques.type_libelle` (4 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| générique | 8 780 |
| princeps | 1 823 |
| générique substituable | 63 |
| génériques par complémentarité posologique | 36 |

### `avis_smr.valeur_smr` (9 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| Important | 9 671 |
| Insuffisant | 2 859 |
| Modéré | 1 688 |
| Faible | 1 172 |
| Commentaires | 99 |
| Non précisé | 88 |
| Important conditionnel | 18 |
| Faible conditionnel | 13 |

### `avis_asmr.valeur_asmr` (7 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| V | 7 802 |
| IV | 1 282 |
| III | 612 |
| II | 208 |
| Commentaires sans chiffrage de l'ASMR | 160 |
| I | 85 |
| V dans l'attente de données | 15 |

### `conditions_prescription.condition` (163 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| liste I | 10 986 |
| médicament nécessitant une surveillance particulière pendant le traitement | 1 753 |
| prescription hospitalière | 1 369 |
| liste II | 1 288 |
| prescription réservée aux spécialistes et services ONCOLOGIE MEDICALE | 808 |
| réservé à l'usage HOSPITALIER | 793 |
| prescription réservée aux médecins compétents en CANCEROLOGIE | 779 |
| prescription réservée aux spécialistes et services HEMATOLOGIE | 727 |

### `disponibilites.statut` (4 valeurs distinctes)

| Valeur | Lignes |
|---|---:|
| Tension d'approvisionnement | 521 |
| Remise à disposition | 117 |
| Rupture de stock | 62 |
| Arrêt de commercialisation | 25 |
