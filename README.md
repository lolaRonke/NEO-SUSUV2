# NEO-SUSU

L'épargne communautaire (tontine) digitale pour la diaspora africaine.
Application web mobile (PWA) en HTML/CSS/JS, avec Supabase pour les comptes et les données.

NEO-SUSU · SIREN 914 419 494

## Pages

| Page | Rôle |
|---|---|
| `index.html` | Accueil, accès au mode démo |
| `signup.html` / `login.html` / `reset-password.html` | Inscription, connexion (email ou Google), mot de passe oublié |
| `dashboard.html` | Tableau de bord : montants reçus/cotisés, score, liste des tontines |
| `create-tontine.html` | Créer une tontine (code d'invitation généré) |
| `join-tontine.html` | Rejoindre avec un code ou un lien `join-tontine.html?code=XXXXXX` |
| `tontine-detail.html` | Membres, ordre de passage, paiement du tour, invitation |
| `profile.html` | Infos personnelles, mot de passe, langue |
| `kyc.html` | Vérification d'identité : pièce (recto/verso) + selfie |
| `mes-donnees.html` / `confidentialite.html` | Consentements, Score NEO expliqué, export et suppression des données ; politique de confidentialité (à faire valider par un avocat) |
| `admin.html` | Statistiques et validation des identités (réservé aux comptes `is_admin`) |

Fichiers communs : `neo-susu.css` (charte), `app.js` (langue FR/EN, Supabase, démo), `config.js` (URL et clé publique Supabase).

## Fonctionnement d'une tontine

1. L'organisateur crée la tontine et reçoit le pot au tour 1.
2. Les membres rejoignent avec le code ; l'ordre de passage suit l'ordre d'arrivée.
3. La tontine démarre quand elle est complète (ou quand l'organisateur la lance, 2 membres min.).
4. À chaque tour, chacun déclare avoir payé ; quand tout le monde a payé, le pot est attribué au bénéficiaire du tour et le tour suivant commence.
5. Après le dernier tour, la tontine passe en « Terminée ».

Formules (choisies par l'organisateur·rice, appliquées à toute la tontine) et frais NEOSUSU ajoutés à chaque cotisation :

| Formule | Prix | Membres | Frais par cotisation |
|---|---|---|---|
| Free | 0 € | 2 à 6 (1 tontine en cours) | 1,9 % + 0,30 € |
| Premium | 4,99 €/mois | 7 à 15, tontines illimitées | 1,2 % + 0,30 € |
| Business | 14,99 €/mois | 16 à 50, tontines illimitées | 0,8 % + 0,30 € |

Business inclut en plus : support prioritaire ; bientôt : relances automatiques des retardataires, co-organisateur·rice, export Excel.
Les frais sont calibrés pour couvrir les frais indicatifs de CentralPay (prélèvement SEPA : 0,5 % + 0,20 € HT) ; à ajuster avec la grille définitive. La part fixe de 0,30 € s'applique en euros et en livres.

> Le paiement en ligne (carte, Mobile Money) n'est pas encore branché : le bouton « J'ai payé ma part » enregistre le versement fait à l'organisateur.

## Base de données

Les scripts sont dans `supabase/`, à exécuter **dans l'ordre** (SQL Editor → coller le fichier → Run) :

1. `schema.sql` — tables, sécurité RLS, fonctions des tontines
2. `002_kyc.sql` — vérification d'identité (espace de stockage privé `kyc`, dossiers, validation admin)
3. `003_rgpd_smart_data.sql` — consentements, journal d'événements, demandes RGPD, Score NEO (pages `mes-donnees.html` et `confidentialite.html`)

## Vérification d'identité (KYC)

- L'utilisateur choisit sa pièce (passeport, carte d'identité, titre de séjour, permis), envoie le recto, le verso (sauf passeport) et un selfie. Les photos sont réduites dans le téléphone avant l'envoi (8 Mo max ; JPG, PNG, WEBP ou PDF).
- Les fichiers vont dans un espace privé : chacun ne voit que les siens, seuls les administrateurs voient tout. Ils ne peuvent pas être modifiés après l'envoi.
- Statuts : non envoyé → en cours → vérifié, ou refusé (avec motif, l'utilisateur peut renvoyer).
- La validation se fait à la main dans `admin.html` (photos affichées via des liens temporaires de 10 minutes).

Pour donner les droits administrateur à un compte :

```sql
update public.profiles set is_admin = true where id = (select id from auth.users where email = 'votre@email.com');
```

Réglages à faire dans Supabase → Authentication → URL Configuration : mettre l'adresse du site (ex. `https://lolaronke.github.io/NEO-SUSUV2/`) dans **Site URL** et **Redirect URLs**. Pour « Continuer avec Google », activer le fournisseur Google dans Authentication → Providers.
