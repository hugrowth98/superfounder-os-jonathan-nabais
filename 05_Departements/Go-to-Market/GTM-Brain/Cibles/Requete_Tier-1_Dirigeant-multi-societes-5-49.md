---
type: 'requete'
statut: 'a-tester'
hub: '[[Requetes-booleennes]]'
source: 'construire_requete_salesnav.py, 2026-12-24'
maj: '2026-12-24'
outil: 'sales-navigator'
icp: '[[ICP_Tier-1_Dirigeant-multi-societes-5-49]]'
volume: null
url: 'https://www.linkedin.com/sales/search/people?query=(filters%3AList((type%3ACURRENT_TITLE%2Cvalues%3AList((text%3A%2528%2522CEO%2522%2520OR%2520%2522Pr%25C3%25A9sident%2522%2520OR%2520%2522G%25C3%25A9rant%2522%2520OR%2520%2522Directeur%2520G%25C3%25A9n%25C3%25A9ral%2522%2520OR%2520%2522Fondateur%2522%2520OR%2520%2522Cofondateur%2522%2520OR%2520%2522Dirigeant%2522%2529%2520NOT%2520%2528%2522assistant%2522%2520OR%2520%2522adjoint%2522%2520OR%2520%2522stagiaire%2522%2520OR%2520%2522alternant%2522%2520OR%2520%2522vice-pr%25C3%25A9sident%2522%2520OR%2520%2522expert-comptable%2522%2529%2CselectionType%3AINCLUDED)))%2C(type%3ARELATIONSHIP%2Cvalues%3AList((id%3AF%2Ctext%3ARelations%2520de%25201er%25C2%25A0niveau%2CselectionType%3AINCLUDED)))%2C(type%3AREGION%2Cvalues%3AList((id%3A105015875%2Ctext%3AFrance%2CselectionType%3AINCLUDED)))%2C(type%3ACOMPANY_HEADCOUNT%2Cvalues%3AList((id%3AB%2Ctext%3A1-10%2CselectionType%3AINCLUDED)%2C(id%3AC%2Ctext%3A11-50%2CselectionType%3AINCLUDED)))))&viewAllFilters=true'
---

# Tier 1 · Dirigeant multi societes 5 49

**Tier :** [[ICP_Tier-1_Dirigeant-multi-societes-5-49]]

```
("CEO" OR "Président" OR "Gérant" OR "Directeur Général" OR "Fondateur" OR "Cofondateur" OR "Dirigeant") NOT ("assistant" OR "adjoint" OR "stagiaire" OR "alternant" OR "vice-président" OR "expert-comptable")
```

**Filtres :** France, effectif 1-10 et 11-50, relations de 1er niveau

**URL :** dans le frontmatter, à coller dans Sales Navigator.

**Volume :** à noter au premier lancement.

**Constat :** le profil compte 8 331 relations, dont une part inconnue de dirigeants. Sales Navigator ne sait pas filtrer le nombre de sociétés d'une personne.

**Recommandation :** commencer par le 1er niveau, parce que ces personnes acceptent déjà un message. Puis vérifier la deuxième société sur l'annuaire des entreprises (annuaire-entreprises.data.gouv.fr) avant d'écrire.

Version sans le filtre de relation, pour la suite :

```
https://www.linkedin.com/sales/search/people?query=(filters%3AList((type%3ACURRENT_TITLE%2Cvalues%3AList((text%3A%2528%2522CEO%2522%2520OR%2520%2522Pr%25C3%25A9sident%2522%2520OR%2520%2522G%25C3%25A9rant%2522%2520OR%2520%2522Directeur%2520G%25C3%25A9n%25C3%25A9ral%2522%2520OR%2520%2522Fondateur%2522%2520OR%2520%2522Cofondateur%2522%2520OR%2520%2522Dirigeant%2522%2529%2520NOT%2520%2528%2522assistant%2522%2520OR%2520%2522adjoint%2522%2520OR%2520%2522stagiaire%2522%2520OR%2520%2522alternant%2522%2520OR%2520%2522vice-pr%25C3%25A9sident%2522%2520OR%2520%2522expert-comptable%2522%2529%2CselectionType%3AINCLUDED)))%2C(type%3AREGION%2Cvalues%3AList((id%3A105015875%2Ctext%3AFrance%2CselectionType%3AINCLUDED)))%2C(type%3ACOMPANY_HEADCOUNT%2Cvalues%3AList((id%3AB%2Ctext%3A1-10%2CselectionType%3AINCLUDED)%2C(id%3AC%2Ctext%3A11-50%2CselectionType%3AINCLUDED)))))&viewAllFilters=true
```

Utilisée par : [[Demo-Multi-societes]], [[Holding-recente]]

## Liens

<!-- gtm:liens -->
- **Campagnes** : [[Demo-Multi-societes]], [[Holding-recente]]
- **ICP (tiers)** : [[ICP_Tier-1_Dirigeant-multi-societes-5-49]]
<!-- gtm:liens-fin -->
