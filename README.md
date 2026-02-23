# Calculateur de pénalité de retard

Application web simple pour calculer une pénalité de retard à partir de :
- montant de facture,
- taux annuel de pénalité,
- nombre de jours de retard.

## Exécution

### Avec npm (recommandé)

Prérequis : Node.js 18+.

```bash
npm start
```

Puis ouvrez :

- http://localhost:4173

> Port personnalisable : `PORT=8080 npm start`

### Sans npm (alternative)

```bash
python3 -m http.server 4173
```

Puis ouvrez :

- http://localhost:4173

## Formule

`pénalité = montant × (taux / 100) × (jours / 365)`
