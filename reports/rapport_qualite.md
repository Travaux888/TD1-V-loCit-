# Rapport de qualité des données

- Base : `mysql+pymysql://velocite:***@localhost:3307/velocite_legacy`
- Date : 2026-12-14 15:35
- Règles exécutées : 21 | OK : 2 | KO : 19 | Erreurs : 0

| Statut | Règle | Table | Dimension | Sévérité | Anomalies | Description |
|---|---|---|---|---|---:|---|
| KO | CLI_NOM_MANQUANT | clients | complétude | bloquant | 5 | Nom du client absent (NULL ou vide) |
| KO | LOC_CLIENT_ORPHELIN | locations | intégrité | bloquant | 11 | Location rattachée à un client inexistant |
| KO | CLI_PRENOM_MANQUANT | clients | complétude | bloquant | 4 | Prénom du client absent (NULL ou vide), refusé par la cible (CHECK prenom non vide) |
| KO | CLI_EMAIL_DOUBLON | clients | unicité | bloquant | 15 | Même adresse email utilisée par plusieurs clients (sans tenir compte des majuscules ni des espaces) |
| KO | CLI_EMAIL_INVALIDE | clients | validité | majeur | 12 | Email sans structure minimale x@y.z (le client ne peut pas être contacté) |
| KO | CLI_EMAIL_ESPACES | clients | conformité | mineur | 8 | Email avec des espaces parasites avant ou après l'adresse |
| KO | CLI_TEL_FORMAT | clients | conformité | bloquant | 45 | Téléphone qui n'est pas sur 10 caractères commençant par 0 (+33, espaces...) |
| KO | CLI_DATE_INSCRIPTION_FORMAT | clients | conformité | bloquant | 50 | Date d'inscription absente ou pas au format AAAA-MM-JJ (JJ/MM/AAAA, AAAAMMJJ...) |
| KO | CLI_NAISSANCE_INVRAISEMBLABLE | clients | validité | bloquant | 6 | Date de naissance avant 1900 ou après 2010 (client trop âgé, pas né ou moins de 16 ans) |
| KO | CLI_INSCRIPTION_AVANT_NAISSANCE | clients | cohérence | majeur | 3 | Client inscrit avant sa date de naissance (dates au format AAAA-MM-JJ uniquement) |
| KO | CLI_ENCODAGE_CASSE | clients | conformité | mineur | 10 | Nom ou prénom mal encodé (ex. "Ã©" au lieu de "é") |
| KO | CLI_AGENCE_ORPHELIN | clients | intégrité | bloquant | 7 | Client rattaché à une agence qui n'existe pas |
| OK | CLI_EMAIL_MANQUANT | clients | complétude | bloquant | 0 | Email du client absent (NULL ou vide), obligatoire dans la cible |
| OK | CLI_INSCRIPTION_FUTURE | clients | validité | majeur | 0 | Date d'inscription dans le futur (format AAAA-MM-JJ uniquement) |
| KO | VEL_TYPE_HORS_REFERENTIEL | velos | conformité | bloquant | 9 | Type de vélo hors référentiel (autorisés classique, electrique, cargo) |
| KO | VEL_NUMERO_SERIE_DOUBLON | velos | unicité | bloquant | 4 | Même numéro de série attribué à plusieurs vélos |
| KO | LOC_VELO_ORPHELIN | locations | intégrité | bloquant | 6 | Location d'un vélo qui n'existe pas |
| KO | LOC_FIN_AVANT_DEBUT | locations | cohérence | bloquant | 8 | Location qui se termine avant d'avoir commencé |
| KO | LOC_MONTANT_NEGATIF | locations | validité | bloquant | 7 | Montant de location négatif (refusé par la cible, CHECK montant >= 0) |
| KO | LOC_MONTANT_ABERRANT | locations | validité | majeur | 3 | Montant de location supérieur à 500 € (erreur de saisie probable) |
| KO | LOC_TERMINEE_SANS_MONTANT | locations | complétude | bloquant | 5 | Location terminée (date de fin renseignée) mais sans montant facturé |
