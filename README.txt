Tuumde — VERSION RENFORCÉE (sécurité de base renforcée)
===========================================================

Fichiers
- index.html : portail public et interface d’administration.
- firestore.rules : règles d’accès et validation des champs.
- README.txt : déploiement et checklist sécurité.

CHANGEMENTS DE SÉCURITÉ
- Firebase obligatoire pour toute publication/modification/suppression.
- Suppression du mode de stockage local pour les annonces administratives.
- Aucun exemple fictif affiché comme offre réelle.
- Visiteurs : lecture limitée aux offres status="active" ET verified=true.
- Brouillons et annonces non vérifiées réservés à l’administrateur.
- UID administrateur contrôlé dans les règles Firestore (la vraie barrière).
- Validation côté Firestore du schéma, types, longueurs et URL HTTPS.
- Refus par défaut des autres collections/documents.

CONFIGURATION
1. Créez/ouvrez Firebase Console : https://console.firebase.google.com/
2. Authentication : activez Email/Password, créez un compte admin dédié.
3. Ajoutez la config Firebase Web dans index.html.
4. Remplacez vpstTIh5wegeMxDRixe6UCtorJh2 par l’UID du compte admin dans
   index.html ET firestore.rules.
5. Firestore Database : déployez firestore.rules en mode production.
6. Hébergez le site sur HTTPS (GitHub Pages ou Firebase Hosting).
7. Testez la lecture anonyme, les brouillons, les écritures par compte non admin,
   puis la publication admin. Les trois premiers cas doivent être bloqués.

MESURES COMPLÉMENTAIRES À ACTIVER DANS LA CONSOLE
- Firebase App Check pour Firestore (Web : reCAPTCHA Enterprise recommandé),
  d'abord en mode monitoring, puis enforcement après tests.
- Protection contre l’énumération des e-mails dans Firebase Authentication.
- MFA/2FA pour le compte administrateur si disponible dans votre configuration
  Firebase/Identity Platform.
- Mot de passe unique et robuste, jamais réutilisé ; compte admin non partagé.
- Alertes de budget Firebase et surveillance des usages inhabituels.
- Revue régulière des utilisateurs Authentication : supprimer tout compte inconnu.
- Sauvegardes/exports Firestore périodiques et procédure de restauration testée.
- Garder les dépendances à jour ; utiliser HTTPS et limiter les scripts tiers.

DONNÉES ET CONFIDENTIALITÉ
- Les annonces publiées sont publiques par nature.
- Ne stockez pas CV, pièces d’identité, coordonnées privées de candidats,
  mots de passe, informations bancaires ni données sensibles dans cette base.
- Si vous ajoutez un formulaire candidat ou des CV, prévoir une architecture
  privée séparée, contrôle d'accès strict, durée de conservation et consentement.
- La configuration Firebase Web et l’UID admin ne sont pas des secrets.
  Ne jamais intégrer de clé privée/service-account ni de secret serveur dans HTML.
- Les règles Firestore, pas le code visible du navigateur, doivent protéger les données.

LIMITES
Cette version durcit l’accès Firestore et réduit le risque d’exposition accidentelle.
Elle ne constitue pas un audit de sécurité ni une garantie absolue contre les fuites.
App Check, MFA, sauvegardes, configuration Auth et tests de règles restent à faire
dans la console Firebase avant une mise en production.


IMPORT / EXPORT DES OFFRES (V2)
--------------------------------
Depuis l’espace administrateur :
- « Importer un fichier JSON » permet d’ajouter jusqu’à 100 annonces d’un coup.
- Les offres importées sont automatiquement enregistrées en brouillon et non vérifiées.
- Contrôlez chaque annonce (source officielle, dates, lien, employeur) puis activez-la et marquez-la vérifiée dans Firestore pour qu’elle apparaisse sur le site.
- « Exporter mes offres (JSON) » télécharge toutes les annonces enregistrées.
- Le fichier JSON préparé par ChatGPT doit contenir un tableau « jobs » ou être directement un tableau. Champs attendus : title, company, location, sector, contract, level, published, deadline, description, url.
- Les dates doivent être au format AAAA-MM-JJ et les liens de candidature en HTTPS.
Exemple de format :
{
  "format": "TUUMDE_JOBS_V1",
  "jobs": [
    {
      "title": "Intitulé",
      "company": "Employeur",
      "location": "Ville / région",
      "sector": "Secteur",
      "contract": "CDD",
      "level": "Bac+2",
      "published": "2026-12-30",
      "deadline": "2027-01-20",
      "description": "Profil et modalités selon la source",
      "url": "https://site-officiel.example/offre"
    }
  ]
}


NOUVELLE IDENTITE VISUELLE TUUMDE
--------------------------------
Le site porte désormais le nom Tuumde, avec logo SVG intégré, slogan « Trouvez votre avenir au Burkina Faso », identité vert / rouge / jaune inspirée des couleurs nationales et des raccourcis vers les offres, concours, stages et régions. Les fonctionnalités Firebase, connexion admin, publication et import/export JSON restent incluses.


INTERFACE TUUMDE — VERSION MAQUETTE
Cette version refond l’accueil : barre d’informations, grand logo et slogan, boutons Connexion/Inscription, navigation verte, bannière hero, recherche multi-critères, raccourcis, bandeau de confiance et affichage responsive. Les fonctions Firebase, administration et import/export JSON sont conservées.


MISE À JOUR DU 30/12/2026
- Firebase Web config du projet tuumde-2ba8d intégrée dans index.html.
- UID administrateur intégré : vpstTIh5wegeMxDRixe6UCtorJh2.
- Bouton « Mot de passe oublié » ajouté au formulaire admin.
- Messages de connexion améliorés pour les erreurs Firebase courantes.
- firestore.rules actualisé avec le même UID.
IMPORTANT : la connexion réelle dépend du compte/mot de passe Authentication et du fournisseur E-mail/Mot de passe activé dans la console. Le code ne peut pas corriger un mot de passe incorrect.


AUTHENTIFICATION — VERSION ACTUALISÉE
-----------------------------------
- Configuration Firebase Web du projet tuumde-2ba8d intégrée à index.html.
- UID admin configuré : vpstTIh5wegeMxDRixe6UCtorJh2.
- Formulaire de connexion avec validation des champs et messages Firebase traduits.
- Bouton « Mot de passe oublié ? » pour envoyer un e-mail Firebase de réinitialisation.
- Après authentification, l’UID est vérifié ; tout autre compte est déconnecté/refusé.

Si la connexion échoue encore : dans Firebase Console > Authentication > Méthode de connexion,
activez E-mail/Mot de passe. Vérifiez que l’adresse saisie correspond à un compte actif,
réinitialisez le mot de passe, puis Authentication > Paramètres > Domaines autorisés :
issouf-sangare.github.io doit être présent. Le code ne peut pas vérifier votre mot de passe
ni confirmer le test réel du service Firebase depuis le fichier local.
