# TD1 VéloCité – Compte rendu qualité des données

BDOE647 · Séance 1 · 14/12/2026

## Méthode

On a d'abord fait le profilage à la main sur la version SQLite (`data/velocite_legacy.db`), c'était plus simple pour tester les requêtes. Avant ça on a vérifié qu'elle contenait bien les mêmes données que le script MySQL. Ensuite on a écrit les règles dans `rules/regles_qualite.yml` et on les a lancées sur les deux bases (MySQL dans Docker et SQLite) : on obtient les mêmes chiffres.

Pour la sévérité, on est partis du schéma cible (`target/01_schema_cible.sql`) en se demandant ce qui se passerait si on migrait la ligne sans la corriger :

- bloquant : PostgreSQL refuse la ligne (NOT NULL, CHECK, UNIQUE ou clé étrangère)
- majeur : la ligne passe mais la donnée est fausse
- mineur : la ligne passe, c'est un problème de forme qu'un script peut corriger (espaces, casse, encodage)

Remarque : dans le docker-compose, MySQL tourne avec la collation `utf8mb4_bin`, donc les comparaisons tiennent compte des majuscules et des accents. Sous SQLite par contre, `LIKE` ne fait pas la différence entre majuscules et minuscules (pour les lettres sans accent). On a fait attention à ne pas écrire de règle qui dépend de ça.

## Partie 0 : mise en place

Q0 : après `docker compose up -d`, on a compté les lignes de la base source :

```sql
SELECT 'agences' AS t, COUNT(*) FROM agences
UNION ALL SELECT 'clients', COUNT(*) FROM clients
UNION ALL SELECT 'velos', COUNT(*) FROM velos
UNION ALL SELECT 'locations', COUNT(*) FROM locations;
```

| Table | Lignes |
| --- | --: |
| agences | 8 |
| clients | 500 |
| velos | 300 |
| locations | 3000 |

La cible est vide : les tables existent (`agence`, `client`, `velo`, `location`, `rejet_migration`) mais elles n'ont aucune ligne.

## Fiche d'anomalies (annexe A)

On a relevé 19 anomalies. Chaque ligne a sa règle dans le YAML, qui renvoie le même nombre.

| ID | Table.colonne | Dimension | Description | Nb | Exemple | Sévérité |
| --- | --- | --- | --- | --: | --- | --- |
| A01 | clients.nom | complétude | Nom du client absent | 5 | id 88 : NULL | bloquant |
| A02 | clients.prenom | complétude | Prénom vide ('' et pas NULL) | 4 | id 45 : '' | bloquant |
| A03 | clients.email | unicité | Même email sur 2 fiches (une en minuscules, une en majuscules) | 15 groupes (30 fiches) | id 32 et 81 : guillaume.mary32@outlook.fr | bloquant |
| A04 | clients.email | validité | Email sans structure x@y.z | 12 | id 185 : lucie.guerin185@gmail | majeur |
| A05 | clients.email | conformité | Espaces en trop à la fin de l'email | 8 | id 9 : 'raymond.toussaint9@laposte.net  ' | mineur |
| A06 | clients.telephone | conformité | Pas 10 chiffres commençant par 0 (30 avec espaces, 15 en +33) | 45 | id 4 : +33648982372 | bloquant |
| A07 | clients.date\_inscription | conformité | Pas au format AAAA-MM-JJ (40 en JJ/MM/AAAA, 10 en AAAAMMJJ) | 50 | id 13 : 28/02/2023, id 5 : 20180925 | bloquant |
| A08 | clients.date\_naissance | validité | Né avant 1900 ou date dans le futur | 6 | id 26 : 1875-07-04, id 236 : 2045-02-28 | bloquant |
| A09 | clients.date\_inscription / date\_naissance | cohérence | Inscrit avant d'être né | 3 | id 51 : né le 2030-01-15, inscrit le 2025-11-25 | majeur |
| A10 | clients.nom | conformité | Problème d'encodage (« Ã© » au lieu de « é ») | 10 | id 27 : FrÃ©dÃ©rique | mineur |
| A11 | clients.id\_agence | intégrité | Agence qui n'existe pas (99 et 42) | 7 | id 41 : agence 42 | bloquant |
| A12 | velos.type\_velo | conformité | Type hors référentiel (vtc, VAE, elec) | 9 | id 17 : vtc | bloquant |
| A13 | velos.numero\_serie | unicité | Même numéro de série sur 2 vélos | 4 numéros (8 vélos) | id 90 et 214 : VC-2018-00090 | bloquant |
| A14 | locations.id\_client | intégrité | Client qui n'existe pas | 11 | id 169 : client 994 | bloquant |
| A15 | locations.id\_velo | intégrité | Vélo qui n'existe pas | 6 | id 540 : vélo 532 | bloquant |
| A16 | locations.date\_fin | cohérence | Fin avant le début | 8 | id 425 : début 2025-05-29 08:30, fin 2025-05-27 10:30 | bloquant |
| A17 | locations.montant | validité | Montant négatif | 7 | id 1977 : -34.12 | bloquant |
| A18 | locations.montant | validité | Montant > 500 € | 3 | id 2562 : 9999.99 | majeur |
| A19 | locations.montant | complétude | Location terminée sans montant | 5 | id 1689 : fin le 2024-05-10, montant NULL | bloquant |

Les 3 clients de A09 sont aussi dans A08 (date de naissance dans le futur).

On n'a pas mis dans la fiche les 20 locations en cours (voir Q8), ni les 5 clients qui avaient moins de 16 ans quand ils se sont inscrits (id 71, 212, 232, 317, 436). Pour ces derniers c'est peut-être des comptes ouverts par un parent, à voir avec VéloCité. Les statuts des vélos et les modes de paiement sont tous corrects.

## Partie 1 : profilage

### Q1 · Complétude des clients

```sql
SELECT SUM(nom IS NULL), SUM(nom = ''), SUM(prenom IS NULL), SUM(prenom = ''),
       SUM(email IS NULL), SUM(email = ''), SUM(telephone IS NULL), SUM(telephone = '')
       -- idem pour date_naissance, date_inscription, id_agence
FROM clients;
```

Résultat : 5 noms à NULL et 4 prénoms vides (''). Toutes les autres colonnes sont remplies.

NULL et '' ce n'est pas pareil : NULL veut dire qu'il n'y a pas de valeur, alors que '' est une chaîne vide (c'est une valeur). `nom = ''` ne ramène pas les NULL et `IS NULL` ne ramène pas les vides, il faut tester les deux. Dans nos règles on a mis `nom IS NULL OR TRIM(nom) = ''` pour attraper aussi les noms remplis avec des espaces.

### Q2 · Format des dates d'inscription

Avec `LENGTH` on trouve 490 dates de 10 caractères et 10 de 8 caractères. Ça ne suffit pas pour conclure, parce que 28/02/2023 fait aussi 10 caractères. On a donc compté avec `LIKE` :

```sql
SELECT CASE WHEN date_inscription LIKE '____-__-__' THEN 'AAAA-MM-JJ'
            WHEN date_inscription LIKE '__/__/____' THEN 'JJ/MM/AAAA'
            WHEN date_inscription LIKE '________'   THEN 'AAAAMMJJ'
            ELSE 'autre' END AS format, COUNT(*)
FROM clients GROUP BY 1;
```

→ 450 en AAAA-MM-JJ, 40 en JJ/MM/AAAA et 10 en AAAAMMJJ.

Petit piège pour la migration : sur les 40 dates en JJ/MM/AAAA, 12 ont un jour inférieur ou égal à 12. Si la conversion se trompe de sens (mois/jour), ces dates seront fausses sans aucun message d'erreur.

### Q3 · Unicité de l'email

Avec `GROUP BY email` il n'y a aucun doublon. Avec `GROUP BY LOWER(TRIM(email))` on en trouve 15, partagés à chaque fois par 2 clients (30 fiches).

Quand on regarde les noms, c'est à chaque fois la même personne (même nom, même prénom) avec une fiche en minuscules et une en majuscules, par exemple les id 32 et 81 (Guillaume Mary). On pense à des doublons créés par un import CSV. Par contre la date de naissance n'est pas la même entre les deux fiches, donc on ne peut pas les fusionner automatiquement. De toute façon la cible a un index unique sur `lower(email)`, la 2e fiche serait refusée.

### Q4 · Validité de l'email et du téléphone

12 emails n'ont pas la structure x@y.z (`TRIM(email) NOT LIKE '%_@_%._%'`). Exemples : id 185 `lucie.guerin185@gmail`, id 212 `catherine.desousa212.free.fr`, id 225 `frederique.legoff225@`.

8 emails ont des espaces en trop (2 espaces à la fin à chaque fois), trouvés avec `LENGTH(email) <> LENGTH(TRIM(email))`.

Pour le téléphone : 455 numéros sont bons, 30 ont des espaces (`06 00 26 19 47`) et 15 sont au format +33 (`+33648982372`). Pas d'autre format. Les deux cas se corrigent facilement par script.

### Q5 · Référentiels

| Colonne | Valeurs (nombre) | Hors référentiel |
| --- | --- | --- |
| velos.type\_velo | classique 154, electrique 112, cargo 25, vtc 6, VAE 2, elec 1 | vtc, VAE, elec (9) |
| velos.statut | actif 259, maintenance 26, reforme 15 | aucun |
| locations.mode\_paiement | CB 1031, abonnement 985, especes 984 | aucun |

VAE et elec, c'est clairement « electrique ». Pour vtc c'est moins sûr, mais on peut s'aider du modèle : l'id 63 est un E-City 500 (électrique) alors que l'id 17 est un Rando 21 (classique). Il faudra valider la correspondance avec le métier.

### Q6 · Intégrité référentielle

Même requête que le modèle de l'énoncé (LEFT JOIN + `IS NULL`) pour chaque relation :

| Relation | Orphelins | Détail |
| --- | --: | --- |
| clients → agences | 7 | agence 99 (5 clients) et agence 42 (2 clients) |
| velos → agences | 0 |  |
| locations → clients | 11 | clients 915 à 994 alors que les id vont de 1 à 500 |
| locations → velos | 6 | vélos 530 à 586 alors que les id vont de 1 à 300 |

On suppose que des clients et des vélos ont été supprimés sans supprimer leurs locations. Comme il n'y a pas de clé étrangère, rien ne l'empêchait.

### Q7 · Cohérence et validité des locations

8 locations finissent avant d'avoir commencé (`date_fin < date_debut`), par exemple l'id 425 : début le 29/05/2025, fin le 27/05/2025.

Montants : min -34,12 €, max 9 999,99 €, moyenne 25,86 € (sur 2 975 montants renseignés). La moyenne a l'air normale mais pas les extrêmes. Il y a 7 montants négatifs (peut-être des remboursements saisis en négatif) et 3 au-dessus de 500 € : 1 250, 4 800 et 9 999,99. Le 9 999,99 ressemble à une valeur mise par défaut. Si on enlève ces 10 lignes, les montants vont de 2,17 € à 39 € et la moyenne descend à 20,56 €.

### Q8 · Locations sans date de fin

20 locations n'ont pas de date de fin, et ces 20 ont aussi un montant NULL. Pour nous ce n'est pas une anomalie : ce sont des locations en cours, pas encore payées. La cible les accepte d'ailleurs (`date_fin` peut être NULL, et le montant n'est obligatoire que si la location est terminée). Ce qui est bizarre, c'est que certaines ont commencé en janvier 2024. Une location en cours depuis aussi longtemps, c'est suspect (vélo pas rendu ou retour pas saisi), à faire vérifier.

Par contre les 5 locations terminées sans montant sont de vraies anomalies : elles ne respectent pas `ck_location_montant`. Pour la migration il faudra soit recalculer le montant (durée × tarif), soit les mettre dans `rejet_migration`.

### Q9 · Encodage

10 clients ont un nom avec des caractères bizarres, par exemple `FrÃ©dÃ©rique` ou `LefÃ¨vre` (trouvés avec `nom LIKE '%Ã%'`). Rien dans les prénoms.

C'est un problème de double encodage : le texte était en UTF-8, il a été relu comme du Latin-1, puis réenregistré en UTF-8. En UTF-8 le « é » fait 2 octets (C3 A9), qui ont été relus comme deux caractères, « Ã » et « © ». Sûrement un import CSV avec le mauvais encodage. Ça se corrige en refaisant la conversion dans l'autre sens.

### Q10 · Vraisemblance

Dates de naissance : 6 ne sont pas plausibles. 3 sont avant 1900 (1875-07-04, 1890-03-12, 1899-12-31) et 3 sont dans le futur (2030, 2031, 2045). Le 1899-12-31 ressemble plus à une date par défaut d'un logiciel qu'à une vraie date. Tous les autres clients ont plus de 16 ans.

Numéros de série : ils ne sont pas uniques. 4 numéros sont utilisés par 2 vélos : VC-2018-00090 (vélos 90 et 214), VC-2018-00188 (56 et 188), VC-2022-00137 (137 et 207) et VC-2022-00200 (106 et 200). À chaque fois le numéro correspond à l'id d'un des deux vélos, donc l'autre a sûrement été créé par copie.

## Partie 2 : automatisation

### 2.1 · Script avec les 2 règles fournies

CLI\_NOM\_MANQUANT trouve 5 lignes et LOC\_CLIENT\_ORPHELIN en trouve 11. Le code retour (`echo $LASTEXITCODE`) vaut 1.

En lisant `check_quality.py` : 0 = aucune règle bloquante en échec, 1 = au moins une règle bloquante KO (ici LOC\_CLIENT\_ORPHELIN), 2 = une règle en erreur. Ça permet d'arrêter une migration automatiquement dans un script ou une CI, sans avoir à lire le rapport.

### 2.2 · Nos règles

On a ajouté 19 règles, donc 21 avec les 2 fournies : 17 viennent de la fiche, et on en a ajouté 2 après la partie 3 (CLI\_EMAIL\_MANQUANT et CLI\_INSCRIPTION\_FUTURE).

| Dimension | Règles |
| --- | --- |
| complétude | CLI\_NOM\_MANQUANT, CLI\_PRENOM\_MANQUANT, CLI\_EMAIL\_MANQUANT, LOC\_TERMINEE\_SANS\_MONTANT |
| unicité | CLI\_EMAIL\_DOUBLON, VEL\_NUMERO\_SERIE\_DOUBLON |
| validité | CLI\_EMAIL\_INVALIDE, CLI\_NAISSANCE\_INVRAISEMBLABLE, CLI\_INSCRIPTION\_FUTURE, LOC\_MONTANT\_NEGATIF, LOC\_MONTANT\_ABERRANT |
| cohérence | CLI\_INSCRIPTION\_AVANT\_NAISSANCE, LOC\_FIN\_AVANT\_DEBUT |
| intégrité | LOC\_CLIENT\_ORPHELIN, CLI\_AGENCE\_ORPHELIN, LOC\_VELO\_ORPHELIN |
| conformité | CLI\_EMAIL\_ESPACES, CLI\_TEL\_FORMAT, CLI\_DATE\_INSCRIPTION\_FORMAT, CLI\_ENCODAGE\_CASSE, VEL\_TYPE\_HORS\_REFERENTIEL |

Pour que ça marche sur MySQL et sur SQLite, on s'est limités à `LIKE`, `TRIM`, `LOWER`, `LENGTH`, `CURRENT_DATE` et à des sous-requêtes avec un alias (MySQL l'exige). Les dates sont comparées comme du texte, ce qui ne marche que si elles sont en AAAA-MM-JJ. On n'a pas utilisé `REGEXP`, `GLOB`, `CHAR_LENGTH`, `STR_TO_DATE` ni `date()`, qui n'existent que d'un côté.

On a aussi changé la sévérité de CLI\_NOM\_MANQUANT : elle était en majeur, on l'a mise en bloquant parce que `nom` est `NOT NULL` dans la cible. C'est commenté dans le YAML.

### 2.3 · Vérification

1. Toutes les règles donnent le même nombre que la fiche. Au début on avait un écart sur CLI\_EMAIL\_DOUBLON : la règle renvoie 15 parce qu'elle compte des groupes d'emails, alors qu'on avait noté 30 fiches. Les deux sont justes, on a mis les deux dans la fiche. Les 2 règles ajoutées après la partie 3 renvoient 0 sur la base legacy. Code retour final : 1.
2. On a mis volontairement `locatons` au lieu de `locations` dans LOC\_MONTANT\_NEGATIF. Le script ne plante pas : la règle passe en ERREUR (`no such table: locatons`), les autres règles tournent quand même et l'erreur apparaît dans le rapport. Code retour : 2. C'est mieux comme ça, une règle cassée qui renverrait 0 ferait croire que tout va bien.
3. Justification de deux sévérités :

- LOC\_CLIENT\_ORPHELIN (bloquant) : dans la cible, `location.id_client` a une clé étrangère vers `client`. Les 11 lignes seraient refusées, et si le chargement se fait en une seule transaction, c'est tout le lot qui échoue. On ne peut pas deviner le bon client, donc soit rejet dans `rejet_migration`, soit décision du métier.
- LOC\_MONTANT\_ABERRANT (majeur) : le montant est en `NUMERIC(8,2)` avec juste `CHECK (montant >= 0)`, donc 9 999,99 passe sans problème. La migration marche mais le chiffre d'affaires est faux, et personne ne s'en rend compte. C'est justement pour ça qu'il faut cette règle.

Au passage, bloquant ne veut pas dire difficile à corriger : CLI\_TEL\_FORMAT est bloquant (`CHAR(10)` et le `CHECK` refusent +33648982372), mais un petit script de nettoyage suffit.

## Partie 3 : données synthétiques

Sur les 18 cas aux limites, nos règles en détectent 8. Sur les 10 qui passent, 6 sont des données correctes (c'est normal qu'elles passent), 2 sont douteuses mais valides (l'emoji et l'injection SQL) et 2 sont de vrais trous : le nom de 101 caractères et le 30 février. Au premier lancement, l'email NULL et la date d'inscription dans le futur passaient aussi, du coup on a ajouté une règle pour chacun.

### 3.1 · Quelle règle détecte quoi

| Cas de test | Règle | Commentaire |
| --- | --- | --- |
| nom\_vide | CLI\_NOM\_MANQUANT | détecté |
| nom\_espaces\_seuls | CLI\_NOM\_MANQUANT | détecté grâce au TRIM |
| email\_null | CLI\_EMAIL\_MANQUANT | passait au début : `TRIM(NULL) NOT LIKE ...` donne NULL, donc CLI\_EMAIL\_INVALIDE ne compte pas la ligne |
| email\_sans\_arobase | CLI\_EMAIL\_INVALIDE | détecté |
| date\_inscription\_future | CLI\_INSCRIPTION\_FUTURE | passait au début (le format est bon) |
| telephone\_trop\_long | CLI\_TEL\_FORMAT | détecté (12 caractères) |
| agence\_zero, agence\_negative | CLI\_AGENCE\_ORPHELIN | détectés |
| nom\_trop\_long\_101 | aucune | passe à travers (voir 3.3) |
| date\_naissance\_impossible | aucune | passe à travers (voir 3.2) |
| nom\_emoji | aucune | passe, c'est valide en UTF-8 mais bizarre pour un prénom |
| nom\_injection\_sql | aucune | passe, ce n'est que du texte dans la base |
| nom\_longueur\_max\_100, nom\_unicode, nom\_apostrophe | aucune | normal, ce sont des noms valides |
| email\_majuscules | aucune | normal, tout seul ce n'est pas un doublon |
| date\_naissance\_borne\_1900, date\_naissance\_bissextile | aucune | normal, 1900-01-01 est dans la borne et le 29/02/2000 existe |

Sur `synthetique.db` : 6 règles KO, 7 OK, code retour 1 (rapport dans `reports/rapport_synthetique.md`).

### 3.2 · La date 2003-02-30

Elle a le bon format, donc `LIKE '____-__-__'` la laisse passer, mais le 30 février n'existe pas. PostgreSQL refusera de la convertir en `DATE`, donc la ligne sera rejetée à la migration. Nos règles vérifient la forme, pas si la date existe vraiment.

Pour la détecter il faut demander au moteur de convertir la date :

- SQLite : `date('2003-02-30')` ne renvoie pas NULL, il « corrige » en 2003-03-02 (on a testé). Donc la règle serait `date(col) IS NULL OR date(col) <> col`.
- MySQL : `STR_TO_DATE(col, '%Y-%m-%d') IS NULL`. On a testé sur notre conteneur, ça renvoie bien NULL.

Par contre ce n'est pas portable, il faudrait une version de la règle par moteur.

### 3.3 · Le nom de 101 caractères

SQLite ne tient pas compte de la taille des VARCHAR, il accepte tout. MySQL 8.4 est en mode strict par défaut (on a vérifié avec `SELECT @@sql_mode`, il y a `STRICT_TRANS_TABLES`), donc l'INSERT est refusé avec l'erreur « Data too long for column 'nom' ». Sans le mode strict, MySQL couperait à 100 caractères avec juste un warning, et on perdrait des données sans le voir. PostgreSQL refuse aussi.

Donc SQLite c'est bien pour profiler, mais pas pour tester les contraintes. Les tests de migration doivent être faits sur le même moteur que la cible, sinon un test peut passer alors que la vraie migration plantera.

### 3.4 · Pourquoi une graine fixe

Avec une graine fixe (`--seed`, 2026 par défaut), Faker génère exactement les mêmes données à chaque fois. Les tests sont donc reproductibles : on peut comparer deux migrations à blanc, rejouer un bug, et un autre binôme obtient les mêmes chiffres que nous.

## Pour aller plus loin

Dates de naissance impossibles : sur la base legacy, toutes les dates de naissance sont en AAAA-MM-JJ et aucune n'est impossible (on a converti toutes les dates pour vérifier). Les règles seraient :

```sql
-- SQLite : date() corrige 2003-02-30 en 2003-03-02, donc on compare
SELECT COUNT(*) FROM clients
WHERE date(date_naissance) IS NULL OR date(date_naissance) <> date_naissance;

-- MySQL : STR_TO_DATE renvoie NULL si la date n'existe pas
SELECT COUNT(*) FROM clients
WHERE STR_TO_DATE(date_naissance, '%Y-%m-%d') IS NULL;
```

Inscription avant la naissance : c'est notre règle CLI\_INSCRIPTION\_AVANT\_NAISSANCE (3 clients). Elle ne prend que les dates en AAAA-MM-JJ, parce que la comparaison de texte ne marche que dans ce format, donc les 50 dates mal formatées lui échappent. Pour les prendre en compte il faudrait remettre les JJ/MM/AAAA dans l'ordre avec `SUBSTR`, mais la concaténation n'est pas la même partout (`||` sous SQLite, `CONCAT()` sous MySQL). Le plus propre serait de convertir toutes les dates en vrai type `DATE` pendant la migration et de faire ce contrôle sur la cible. On a quand même vérifié en Python avec les 3 formats : on retombe sur les mêmes 3 clients.
