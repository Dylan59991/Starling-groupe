# Starling Group — Activation des comptes Supabase

État actuel : les pages et formulaires d'authentification sont intégrés au dépôt, mais les comptes ne sont **pas activés** tant qu'un projet Supabase n'a pas été créé et configuré.

## Configuration nécessaire

1. Créer un projet Supabase dans l'organisation choisie (la création peut avoir un coût selon l'offre).
2. Depuis le projet, récupérer **Project URL** et **publishable key** (clé publique `sb_publishable_...`).
3. Dans `supabase-config.js`, renseigner ces deux valeurs, **jamais** la clé `service_role` / une clé secrète.
4. Supabase Dashboard > Authentication > URL Configuration :
   - Site URL : `https://legendary-axolotl-60bc2b.netlify.app`
   - Redirect URLs : `https://legendary-axolotl-60bc2b.netlify.app/account.html`
5. Supabase Dashboard > Authentication > Providers > Email : vérifier que les inscriptions par e-mail sont activées et que la confirmation d'adresse est exigée.
6. Configurer un expéditeur SMTP fiable et les protections anti-abus / limites d'envoi avant un usage public important.
7. Vérifier sur l'URL de production : inscription, e-mail de confirmation, connexion, actualisation de page, déconnexion, mot de passe oublié et modification du profil.

## Architecture actuelle

- `account.html` : formulaires d'inscription, connexion, réinitialisation de mot de passe et édition de l'alias du profil.
- `settings.js` : paramètres de langue et d'apparence, lien vers l'espace membre.
- `supabase-config.js` : uniquement URL de projet et clé publique ; vide jusqu'à l'activation.
- SDK client Supabase JS 2.120.0 chargé depuis jsDelivr lorsque la configuration existe.

Les comptes sont gérés par **Supabase Auth**, non par du stockage de mots de passe dans le site. L'alias du profil utilise la donnée utilisateur Supabase `user_metadata.display_name` (sans lui attribuer de droits d'administration). Aucune table personnalisée, permission de rôle ou contrôle d'accès privé côté serveur n'a encore été implémenté.

Le site étant statique, aucune zone privée sensible ne doit reposer uniquement sur le masquage d'éléments HTML : les données privées futures devront être protégées par les règles RLS sur Supabase.
