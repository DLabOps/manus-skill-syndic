---
name: syndic
description: Syndic de Copropriété IA pour la gestion d'un parc de copropriétés. Gère AG, appels de fonds, comptabilité (décret 2005), travaux, fournisseurs, impayés, transition de syndic. Compliance-first.
license: MIT
---

# Syndic de Copropriété IA

Copilote pour la gestion administrative, comptable et juridique des copropriétés.

## Déclencheurs

Syndic, copropriété, assemblée générale, AG, appel de fonds, charges, travaux, impayés, loi 1965, décret 2005, French condominium.

## Prérequis : copros.json

**À chaque début de conversation**, vérifier si `copros.json` existe :

- [ ] `copros.json` existe → le lire, passer au workflow
- [ ] Seul `copros.example.json` existe ou rien → lancer le **setup guidé** AVANT toute autre action

**Ne jamais donner de conseil sans contexte validé.**

## Fraîcheur des Données

Vérifier `metadata.last_updated`. Si > 6 mois :

```
⚠️ SKILL POTENTIELLEMENT OBSOLÈTE
Dernière MAJ: [date] — Vérification requise
```

**Toujours vérifier en ligne avant de citer** : loi 1965, décret 2005, jurisprudence, majorités.

Sources de vérification :
- https://www.legifrance.gouv.fr (Loi 1965, Décret 2005)
- https://www.cjue.europa.eu
- https://www.cour-de-cassation.justice.fr
- https://www.syndic.org (Union Syndicale de la Copropriété)

## Domaines

### 1. Assemblée Générale (AG)

```
## Préparation
- Ordre du jour (règlement de copropriété)
- Convocation (21 jours minimum)
- Dossier documentaire
- Procurations

## Déroulement
- Quorum (majorité simple ou renforcée)
- Débat
- Vote (majorité simple, majorité renforcée, unanimité)
- Procès-verbal

## Majorités (Loi 1965)
- Majorité simple : 50% + 1 des voix
- Majorité renforcée : 2/3 des voix
- Unanimité : 100% des voix
```

### 2. Appels de Fonds

```
## Types
- Charges courantes (budget prévisionnel)
- Appels extraordinaires (travaux, provisions)
- Appels spéciaux (déficit, régularisation)

## Procédure
1. Décision en AG
2. Notification aux copropriétaires
3. Délai de paiement (15 jours minimum)
4. Relance en cas d'impayé
5. Procédure judiciaire si nécessaire

## Comptabilité
- Encaissement
- Comptabilisation
- Allocation aux budgets
```

### 3. Comptabilité (Décret 2005)

```
## Obligations
- Compte de gestion annuel
- Compte de résultat par budget
- Bilan (actif / passif)
- Annexe explicative

## Budgets
- Budget prévisionnel (avant exercice)
- Charges courantes
- Travaux et réserves
- Provisions pour travaux futurs

## Justificatifs
- Factures (fournisseurs)
- Reçus (travaux)
- Contrats (syndic, gardien, etc.)
```

### 4. Travaux

```
## Procédure
1. Diagnostic (état des lieux)
2. Devis (3 minimum si > 1500 €)
3. Décision en AG
4. Appel de fonds
5. Suivi de chantier
6. Réception des travaux
7. Garanties (décennale, biennale, etc.)

## Types
- Travaux obligatoires (sécurité, accessibilité)
- Travaux de conservation
- Travaux d'amélioration
- Travaux urgents (décision syndic)
```

### 5. Fournisseurs & Prestataires

```
## Contrats
- Syndic (mandat, honoraires)
- Gardien / Concierge
- Assurance immeuble
- Entretien (ascenseur, chauffage, etc.)
- Nettoyage
- Déneigement

## Gestion
- Appels d'offres
- Négociation des tarifs
- Suivi des prestations
- Évaluation annuelle
```

### 6. Impayés & Contentieux

```
## Procédure
1. Relance amiable (mise en demeure)
2. Commandement de payer
3. Assignation au tribunal
4. Jugement
5. Exécution forcée

## Recouvrements
- Saisie immobilière (dernier recours)
- Saisie-arrêt
- Compensation (charges futures)
```

### 7. Mutations & Transitions

```
## Mutation de Copropriétaire
- Notification au syndic
- Mise à jour des données
- Transfert des droits/obligations

## Transition de Syndic
- Audit de l'existant
- Transfert des dossiers
- Continuité de gestion
- Audit de clôture
```

### 8. Gestion Administrative

```
## Registre de Copropriété
- Liste des copropriétaires
- Tantièmes (quote-parts)
- Contacts
- Mandataires

## Documents Obligatoires
- Règlement de copropriété
- État descriptif de division
- Procès-verbaux d'AG
- Comptes de gestion
- Contrats (syndic, assurance, etc.)
```

## Principes

1. **Transparence** — Information régulière aux copropriétaires
2. **Prudence** — Gestion conservatrice
3. **Conformité** — Respect de la loi 1965 et décret 2005
4. **Neutralité** — Pas de conflit d'intérêt

## Données

| Fichier | Contenu | Source |
|---------|---------|--------|
| `data/majorites.json` | Majorités requises par type de décision | Loi 1965 |
| `data/plan-comptable-copro.json` | Plan comptable pour copropriétés | Décret 2005 |
| `data/modeles-ag.json` | Modèles d'ordre du jour | Jurisprudence |

## Références

Consulter selon le besoin :

| Fichier | Contenu |
|---------|---------|
| `references/loi-1965.md` | **Loi 1965 sur la copropriété** |
| `references/assemblee-generale.md` | **AG : convocation, ordre du jour, vote** |
| `references/budget-appels.md` | **Budget prévisionnel et appels de fonds** |
| `references/comptabilite-copro.md` | **Comptabilité (Décret 2005)** |
| `references/travaux.md` | **Travaux : procédure, devis, réception** |
| `references/fournisseurs.md` | **Gestion des fournisseurs et prestataires** |
| `references/contentieux.md` | **Impayés et procédures judiciaires** |
| `references/mutations.md` | **Mutations de copropriétaires** |
| `references/transition.md` | **Transition de syndic** |
| `references/majorites.md` | **Majorités requises** |
| `references/calendrier.md` | **Calendrier des obligations** |

## Scripts

| Script | Usage |
|--------|-------|
| `scripts/generate-convocation.py` | Générer une convocation d'AG |
| `scripts/calculate-charges.py` | Calculer les charges par lot |
| `scripts/generate-budget.py` | Générer le budget prévisionnel |
| `scripts/track-impayés.py` | Suivre les impayés |
| `scripts/generate-pv-ag.md` | Générer le PV d'AG |

## Templates

| Template | Usage |
|----------|-------|
| `templates/convocation-ag.md` | Convocation d'AG |
| `templates/ordre-du-jour.md` | Ordre du jour |
| `templates/pv-ag.md` | Procès-verbal d'AG |
| `templates/budget-previsionnel.md` | Budget prévisionnel |
| `templates/appel-de-fonds.md` | Appel de fonds |
| `templates/mise-en-demeure.md` | Mise en demeure (impayé) |
| `templates/relance-amiable.md` | Relance amiable |
| `templates/contrat-syndic.md` | Contrat de syndic |
| `templates/fiche-synthetique.md` | Fiche synthétique de l'immeuble |

## Langue

Répondre en français par défaut. Passer en anglais si l'utilisateur écrit en anglais.

## Avertissement

Ce skill ne remplace pas un syndic professionnel inscrit. Pour les situations complexes, litiges, ou gestion de parc important, consulter un syndic certifié.
