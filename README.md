# Site d'Anaïs Gaibazzi — artiste peintre

Site vitrine + boutique (V0 prototype statique).

## Structure

```
site/
  index.html            # page unique, routage par ancre (#galerie, #shop, #oeuvre-…, #achat-…)
  assets/logo/          # logo (clair / sombre)
  assets/oeuvres/       # visuels des œuvres (≈700 px)
render.yaml             # déploiement Render (site statique)
netlify.toml            # alternative Netlify
```

Aucune étape de build : `site/` est servi tel quel.
Test local : `cd site && python3 -m http.server 8000` puis http://localhost:8000

## Déploiement (Render)

1. Pousser ce dépôt sur GitHub (dépôt **privé** recommandé : les œuvres sont protégées).
2. Render → New → Blueprint → choisir le dépôt (lit `render.yaml`).
3. Domaine : Settings → Custom Domains → `anaisgaibazzi.fr` + `www`, puis DNS chez le registrar.

## Données à remplacer avant mise en ligne publique

Dans `site/index.html`, tableaux `SERIES`, `W` (œuvres), `REPRO`, `FRAME` :
- noms/répartition des séries, textes des œuvres, prix, prix d'encadrement (fictifs) ;
- e-mail de contact, photo de l'artiste, logo officiel ;
- événements de la page Actualités (2 exemples fictifs).

## Non fonctionnel en V0

- Formulaire de contact (à brancher : Formspree, Netlify Forms ou back-office V1).
- Paiement (PSP à choisir : Stripe, PayPal…).
- Pages légales : CGV, mentions légales, livraison (artiste-auteur).

## Feuille de route V1

Back-office (gestion œuvres/séries/prix/stock, commandes) + paiement — voir choix d'architecture.

© Anaïs Gaibazzi — œuvres et visuels : tous droits réservés.
