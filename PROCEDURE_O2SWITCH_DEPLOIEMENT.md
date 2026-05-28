# Procédure complète : Achat o2switch → Déploiement site Clinique Patte d'Oie

## Contexte du projet

- **Client** : Clinique Patte d'Oie (Bénin)
- **Développeur** : freelance, développeuse expérimentée PHP (Laravel / Symfony)
- **Objectif immédiat** : Page de bienvenue statique HTML/CSS avec coordonnées
- **Objectif futur** : Site dynamique complet avec Laravel ou Symfony
- **Nom de domaine choisi** : `clinique-patte-doie.org`
- **Hébergeur choisi** : o2switch — offre **Grow** (~84€ HT/an)
- **Raison du choix o2switch** : Serveurs en France (proche Bénin), support français, SSH inclus, Composer inclus, compatible Laravel/Symfony, pas besoin de changer d'offre quand le site devient dynamique

---

## ÉTAPE 1 — Achat de l'hébergement et du domaine sur o2switch

### Qui fait quoi
- Le compte o2switch doit être créé **au nom du client** (la clinique)
- Le développeur accompagne le client ou fait la manipulation en sa présence
- Le client fournit : nom, email professionnel, adresse, moyen de paiement

### Procédure d'achat

1. Aller sur **https://www.o2switch.fr/hebergement-debutant/**
2. Cliquer sur **"Commander"**
3. Dans le champ domaine, entrer : `clinique-patte-doie.org`
4. Sélectionner **"Enregistrer un nouveau domaine"** (offert la 1ère année)
5. Remplir le formulaire client :
   - Nom et prénom du responsable clinique
   - Email professionnel de la clinique
   - Adresse postale au Bénin
   - Mot de passe sécurisé
6. Vérifier le prix final avant paiement (TVA normalement non appliquée hors UE)
7. Payer par carte bancaire internationale ou PayPal

### Prix
| Élément | 1ère année | Années suivantes |
|---------|-----------|-----------------|
| Offre Grow | ~84€ HT | ~84€ HT |
| Domaine .org | Offert | ~8,25€ HT |
| **Total** | **~84€** | **~92€ HT/an** |

### Après paiement
- o2switch envoie 2 emails :
  - Confirmation de commande
  - Accès cPanel (URL + identifiants)
- Donner les accès cPanel au développeur pour travailler

---

## ÉTAPE 2 — Accéder au cPanel

1. Ouvrir l'email reçu d'o2switch
2. Cliquer sur le lien cPanel (format : `votredomaine.o2switch.net/cpanel`)
3. Se connecter avec les identifiants reçus

---

## ÉTAPE 3 — Déployer la page HTML statique

### Via le Gestionnaire de fichiers cPanel

1. Dans le cPanel, ouvrir **"Gestionnaire de fichiers"**
2. Naviguer vers le dossier **`public_html`**
3. Cliquer sur **"Téléverser"** (Upload)
4. Uploader le fichier **`index.html`**
5. Attendre quelques secondes

### Vérification
- Ouvrir un navigateur
- Taper `clinique-patte-doie.org`
- La page de bienvenue doit s'afficher

### Via FTP (alternative)
- Logiciel recommandé : **FileZilla** (gratuit)
- Hôte : `clinique-patte-doie.org`
- Identifiants FTP disponibles dans le cPanel → section "Comptes FTP"
- Dossier cible : `/public_html/`

---

## ÉTAPE 4 — Structure du fichier index.html

Le fichier `index.html` est une page statique avec :
- En-tête avec nom de la clinique
- Section hero avec message de bienvenue
- 4 cards de coordonnées : Adresse, Téléphone, Email, Horaires
- Pied de page

**Fichier disponible dans** : `index.html` (même dossier que ce document)

Les balises à remplacer :
- `[NOM CLINIQUE]` → Nom exact
- `[SLOGAN OU PHRASE DE BIENVENUE]` → Phrase d'accueil
- `[ADRESSE COMPLÈTE]` → Adresse
- `[NUMÉRO DE TÉLÉPHONE]` → Téléphone(s)
- `[EMAIL DE LA CLINIQUE]` → Email
- `[JOURS ET HEURES D'OUVERTURE]` → Horaires

---

## ÉTAPE 5 — Évolution vers site dynamique (Laravel / Symfony)

Quand le site doit devenir dynamique, l'offre Grow d'o2switch supporte :
- **SSH** → accès terminal distant
- **Composer** → gestionnaire de dépendances PHP (préinstallé)
- **PHP** → plusieurs versions disponibles dans cPanel
- **MySQL** → bases de données illimitées
- **Git** → clone de dépôt possible via SSH

### Déploiement Laravel/Symfony via SSH

```bash
# Connexion SSH
ssh identifiant@clinique-patte-doie.org

# Aller dans public_html ou dossier dédié
cd public_html

# Cloner le projet
git clone [URL_DU_REPO] .

# Installer les dépendances
composer install --no-dev

# Configurer l'environnement
cp .env.example .env
php artisan key:generate  # Laravel

# Migrations base de données
php artisan migrate  # Laravel
```

---

## Récapitulatif stack technique

| Élément | Choix |
|---------|-------|
| Domaine | `clinique-patte-doie.org` |
| Hébergeur | o2switch — offre Grow |
| Phase 1 | HTML / CSS statique |
| Phase 2 | PHP avec Laravel ou Symfony |
| Base de données | MySQL (inclus o2switch) |
| Déploiement | cPanel (fichiers) ou SSH + Git + Composer |

---

## Contacts utiles

- **o2switch support** : https://www.o2switch.fr/support/
- **FAQ o2switch** : https://faq.o2switch.fr
- **Guide SSH o2switch** : https://faq.o2switch.fr/hebergement-mutualise/acces-ssh-shell-cli-cmdline
- **Guide Composer o2switch** : https://faq.o2switch.fr/guides/php/installer-composer/
- **Guide Symfony o2switch** : https://faq.o2switch.fr/guides/php/heberger-application-symfony/
