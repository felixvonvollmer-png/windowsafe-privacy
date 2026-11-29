---
title: Politique de confidentialité de WindowSafe
lang: fr
---

# Politique de confidentialité de WindowSafe

**Texte traduit automatiquement. En cas de doute, la version anglaise fait foi : https://felixvonvollmer-png.github.io/windowsafe-privacy/privacy-en.html**

Version 0.1.1 · Dernière mise à jour : 29 novembre 2026

WindowSafe est un module complémentaire de Firefox qui conserve une copie de sauvegarde locale de vos fenêtres et onglets normaux, afin que vous puissiez rouvrir une fenêtre perdue. Cette page explique en termes simples ce qu’il enregistre et ce qu’il n’enregistre pas.

**En bref :** WindowSafe fonctionne uniquement sur votre ordinateur. Il n’a ni serveurs, ni comptes, ni suivi, ni analyses, et le module lui-même n’envoie rien nulle part.

## Ce que WindowSafe enregistre

Pour vos fenêtres Firefox normales, il enregistre :

- les adresses (URL) et les titres de vos onglets ouverts, ainsi que leur ordre
- les groupes d’onglets, et si un onglet est épinglé ou muet
- le conteneur d’un onglet (si vous utilisez les conteneurs Firefox)
- la taille et la position de la fenêtre
- le nom de la fenêtre et le groupe de fenêtres que vous attribuez dans WindowSafe

## Où les données sont enregistrées

- **Dans votre profil Firefox**, dans le stockage propre au module (une base de données IndexedDB), ainsi que des marqueurs de session de courte durée.
- **Sous forme de fichiers** : une sauvegarde quotidienne dans votre dossier de téléchargement Firefox (sous-dossier `WindowSafe`), et les exportations que vous créez vous-même à l’endroit de votre choix.

Ces données et fichiers enregistrés **ne sont pas chiffrés**. Ils contiennent des adresses et des titres d’onglets, qui peuvent être sensibles (par exemple, des adresses de pages internes ou personnelles). Conservez les fichiers là où vous conservez vos autres fichiers personnels.

## Ce que WindowSafe n’enregistre jamais

- les fenêtres privées (le module n’est pas autorisé à y fonctionner)
- le contenu des pages
- les mots de passe
- les cookies (voir la remarque sur l’autorisation ci-dessous)
- l’historique de navigation
- tout ce que vous saisissez dans les pages web

## Aucune transmission

WindowSafe n’envoie vos données nulle part. Le module ne contient aucune requête réseau, ne charge aucun code distant et déclare « aucune collecte de données » dans son manifeste. L’importation lit uniquement un fichier que vous choisissez et ne remplace ni ne supprime jamais de données existantes.

## Autorisations et raisons de leur nécessité

- `tabs` : lire les fenêtres et les onglets (adresse, titre, ordre, état épinglé) pour les enregistrer et les rouvrir.
- `tabGroups` : enregistrer et restaurer les groupes d’onglets.
- `sessions` : marquer les fenêtres avec les marqueurs propres à Firefox afin qu’une fenêtre soit reconnue de nouveau après un redémarrage.
- `storage`, `unlimitedStorage` : conserver l’enregistrement local ; les gros profils ont besoin de plus que le quota par défaut.
- `alarms` : planifier la sauvegarde quotidienne et les nouvelles tentatives sans garder le module en cours d’exécution.
- `downloads` : écrire la sauvegarde quotidienne et vos exportations sous forme de fichiers, et gérer uniquement les fichiers de sauvegarde propres à WindowSafe.
- `contextualIdentities` : lire votre liste de conteneurs afin qu’une fenêtre soit rouverte dans le bon conteneur.
- `cookies` : Firefox ne fournit le conteneur d’un onglet qu’avec cette autorisation. WindowSafe l’utilise uniquement à cette fin et ne lit, n’enregistre ni ne modifie jamais les cookies.

WindowSafe ne demande aucun accès aux sites web.

## Suppression de vos données

- **Supprimer le module** efface le stockage du module dans votre profil.
- Les **fichiers de sauvegarde** du dossier de téléchargement (sous-dossier `WindowSafe`) et les **exportations** sont des fichiers ordinaires. Ils ne sont pas supprimés lorsque vous supprimez le module ; supprimez-les vous-même.

## Liens externes (uniquement si vous cliquez)

WindowSafe contient deux liens. Rien n’est contacté tant que vous ne cliquez pas dessus.

- **Retour d’expérience** : ouvre un formulaire Google. Ce que vous y saisissez est transmis au développeur et traité par Google ; la politique de confidentialité de Google s’applique. Le formulaire ne demande pas d’adresse e-mail ; veuillez ne pas saisir de données personnelles ni rien que vous ne souhaitiez pas partager.
- **Faire un don** : ouvre PayPal. La politique de confidentialité de PayPal s’applique ; WindowSafe ne reçoit aucune donnée de paiement.

## Enfants

WindowSafe est un utilitaire généraliste et ne s’adresse pas aux enfants. Il ne collecte de données personnelles de personne.

## Modifications

Si cette politique change, la nouvelle version sera publiée avec le module et la date ci-dessus sera mise à jour.

## Contact

Pour toute question, tout signalement de bogue et toute idée, veuillez utiliser le formulaire de retour d’expérience : https://forms.gle/yt7xFvQc5UJGzPXV7

Le formulaire ne demande ni adresse e-mail ni aucune autre donnée personnelle. Veuillez ne pas en saisir.

---

[English](privacy-en.html) · [Deutsch](privacy-de.html) · [All languages](index.html)
