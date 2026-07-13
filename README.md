# Sas — vente de produits digitaux

App Next.js complète pour vendre des PDF, des licences et des abonnements,
avec paiement Stripe réel, compte client, livraison sécurisée.

## Ce qui est implémenté

- Catalogue de produits (3 types : `PDF`, `LICENSE`, `SUBSCRIPTION`)
- Compte client (inscription / connexion par email + mot de passe)
- Paiement Stripe Checkout (paiement unique **et** abonnement récurrent)
- Webhook Stripe : à la confirmation du paiement, génère automatiquement
  une clé de licence, active l'abonnement, ou débloque le téléchargement
- Téléchargement de PDF sécurisé par lien signé à durée limitée (5 min),
  vérifié contre la commande réelle du client (le fichier n'est jamais
  dans `/public`, donc jamais devinable ou partageable)
- Portail de facturation Stripe pour que le client gère/résilie son abonnement
- Tableau de bord "Mes achats" (téléchargements, clés de licence, statut)

## Installation

```bash
npm install
cp .env.example .env
```

Remplis `.env` :

1. **Stripe** — crée un compte sur [stripe.com](https://stripe.com), reste en
   mode Test. Dans le Dashboard : *Développeurs > Clés API* pour
   `STRIPE_SECRET_KEY`.
2. **Produits Stripe** — dans *Produits*, crée un produit par article que tu
   vends, avec un Price associé :
   - Guide PDF → Price "paiement unique"
   - Licence → Price "paiement unique"
   - Abonnement → Price "récurrent" (mensuel/annuel)

   Copie chaque `price_id` dans `prisma/seed.ts` (remplace les
   `price_REPLACE_...`).
3. **Webhook en local** — installe la [Stripe CLI](https://docs.stripe.com/stripe-cli),
   puis :
   ```bash
   stripe listen --forward-to localhost:3000/api/webhooks/stripe
   ```
   Elle affiche un `whsec_...` à copier dans `STRIPE_WEBHOOK_SECRET`.
4. `NEXTAUTH_SECRET` et `DOWNLOAD_TOKEN_SECRET` : deux valeurs aléatoires
   différentes, par ex. `openssl rand -base64 32`.

Puis :

```bash
npx prisma migrate dev --name init
npm run prisma:seed
npm run dev
```

Le site tourne sur http://localhost:3000.

## Ajouter un vrai PDF à vendre

Dépose le fichier dans `storage/products/` (ex: `guide-strategie-2026.pdf`)
avec le même nom que le champ `fileKey` du produit dans `prisma/seed.ts`
ou dans la base de données. Ce dossier n'est jamais servi directement :
seul `/api/download/[token]` peut y accéder, après vérification d'achat.

## Tester un paiement

En mode Test Stripe, utilise la carte `4242 4242 4242 4242`, une date
future, et n'importe quel CVC. Le webhook local (`stripe listen`) doit
tourner pour que la commande soit créée après paiement.

## Passer en production

- Remplace `DATABASE_URL` par une base Postgres (ex. Neon, Supabase,
  Railway) — le schéma Prisma est déjà compatible, il suffit de changer
  `provider = "postgresql"` dans `prisma/schema.prisma`.
- Bascule les clés Stripe en mode Live et recrée un webhook pointant
  vers `https://ton-domaine.com/api/webhooks/stripe` depuis le Dashboard
  Stripe (pas la CLI).
- Héberge les fichiers `storage/products` sur un stockage objet (S3,
  Cloudflare R2) plutôt que sur le disque local si tu déploies sur
  Vercel — le système de fichiers y est éphémère. La route
  `/api/download/[token]` devra alors streamer depuis ce stockage au
  lieu de `fs/promises`.

## Structure

```
src/app/            pages (catalogue, produit, compte, checkout)
src/app/api/        routes backend (checkout, webhook, download, auth)
src/lib/            Prisma, Stripe, auth, licences, tokens signés
src/components/     UI (cartes produit, boutons d'achat/téléchargement)
prisma/             schéma de base de données + seed
storage/products/   fichiers PDF vendus (jamais public)
```
