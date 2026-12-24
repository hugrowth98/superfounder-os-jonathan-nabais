---
type: exclusions
hub: '[[Cibles]]'
source: 'mandare.co et contexte.md, 2026-12-24'
maj: '2026-12-24'
---

# Qui on ne cible pas, et comment filtrer

## 1. Exclus de la cible

| Exclu | Comment le repérer dans les données | Appliqué par |
|---|---|---|
| Concurrents | Pennylane, Qonto, Okimia, Finthesis, Dougs, Indy, Tiime, Sellsy, Axonaut, Agicap, Abby, Shine dans l'entreprise actuelle | contexte.md |
| Particulier sans société | aucune entreprise au registre. Les commerces et artisans restent dans la cible | contexte.md |
| Pas décisionnaire | titre avec assistant, adjoint, stagiaire, alternant | requête booléenne |
| Groupe à consolider | plus de 5 sociétés ou demande de reporting consolidé | lecture de l'annuaire des entreprises |
| Hors France | siège à l'étranger, comptabilité non française | requête booléenne |
| Trop grande | plus de 50 salariés ou plus de 10 M€ de CA | requête booléenne |

## 2. Exclus de la liste, même s'ils sont dans la cible

| Exclu | Comment le repérer | Appliqué par |
|---|---|---|
| Clients en cours | export de la base clients Mandare et Mandare Ops | [à valider : où vit cette liste ?] |
| Clients des cabinets utilisateurs | liste fournie par chaque cabinet pilote, pour tenir l'engagement publié sur /experts-comptables | à créer avant la campagne cabinets |
| Déjà en discussion | rendez-vous pris ou inscrit à une démo | [à valider : quel CRM utilisez-vous ?] |
| Ne plus contacter | toute personne qui l'a demandé | fichier ne_plus_contacter.csv |
| Doublons | même personne, plusieurs sociétés : une seule ligne par dirigeant | dédoublonnage sur l'URL LinkedIn |

## 3. Comment trier une liste, dans l'ordre

1. Garder les décideurs de la cible.
2. Retirer les exclus de la cible.
3. Dédoublonner contre le CRM.
4. Donner un tier et trier par date du dernier signal.
