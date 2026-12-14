# Rapport de qualité des données

- Base : `sqlite:///data/synthetique.db`
- Date : 2026-12-14 15:35
- Règles exécutées : 13 | OK : 7 | KO : 6 | Erreurs : 0

| Statut | Règle | Table | Dimension | Sévérité | Anomalies | Description |
|---|---|---|---|---|---:|---|
| KO | CLI_NOM_MANQUANT | clients | complétude | bloquant | 2 | Nom du client absent (NULL ou vide) |
| OK | CLI_PRENOM_MANQUANT | clients | complétude | bloquant | 0 | Prénom du client absent (NULL ou vide), refusé par la cible (CHECK prenom non vide) |
| OK | CLI_EMAIL_DOUBLON | clients | unicité | bloquant | 0 | Même adresse email utilisée par plusieurs clients (sans tenir compte des majuscules ni des espaces) |
| KO | CLI_EMAIL_INVALIDE | clients | validité | majeur | 1 | Email sans structure minimale x@y.z (le client ne peut pas être contacté) |
| OK | CLI_EMAIL_ESPACES | clients | conformité | mineur | 0 | Email avec des espaces parasites avant ou après l'adresse |
| KO | CLI_TEL_FORMAT | clients | conformité | bloquant | 1 | Téléphone qui n'est pas sur 10 caractères commençant par 0 (+33, espaces...) |
| OK | CLI_DATE_INSCRIPTION_FORMAT | clients | conformité | bloquant | 0 | Date d'inscription absente ou pas au format AAAA-MM-JJ (JJ/MM/AAAA, AAAAMMJJ...) |
| OK | CLI_NAISSANCE_INVRAISEMBLABLE | clients | validité | bloquant | 0 | Date de naissance avant 1900 ou après 2010 (client trop âgé, pas né ou moins de 16 ans) |
| OK | CLI_INSCRIPTION_AVANT_NAISSANCE | clients | cohérence | majeur | 0 | Client inscrit avant sa date de naissance (dates au format AAAA-MM-JJ uniquement) |
| OK | CLI_ENCODAGE_CASSE | clients | conformité | mineur | 0 | Nom ou prénom mal encodé (ex. "Ã©" au lieu de "é") |
| KO | CLI_AGENCE_ORPHELIN | clients | intégrité | bloquant | 2 | Client rattaché à une agence qui n'existe pas |
| KO | CLI_EMAIL_MANQUANT | clients | complétude | bloquant | 1 | Email du client absent (NULL ou vide), obligatoire dans la cible |
| KO | CLI_INSCRIPTION_FUTURE | clients | validité | majeur | 1 | Date d'inscription dans le futur (format AAAA-MM-JJ uniquement) |
