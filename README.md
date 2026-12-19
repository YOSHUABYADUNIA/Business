# Business — Gestion Financière

Application web autonome pour suivre une activité financière hors ligne : marché, groupes et projets, business plan, caisse, stock et projections sur cinq ans.

## Utilisation

Ouvrir `index.html` dans un navigateur récent. Aucune installation ni connexion réseau n'est nécessaire pour utiliser la page locale.

Les montants sont saisis en BIF. La devise d'affichage globale peut être changée en BIF, USD ou CDF ; les taux de change sont modifiables dans la fenêtre dédiée.

## Données et sauvegardes

- Les données sont enregistrées dans le `localStorage` du navigateur utilisé.
- Exporter régulièrement une sauvegarde JSON avec **Exporter JSON** et la conserver en lieu sûr.
- **Importer JSON** demande une confirmation avant de remplacer les données actuelles.
- La réinitialisation efface les données métier, mais conserve les taux de change actuels.
- Les exports CSV du marché, du journal de caisse et de la clôture sont disponibles dans leurs sections respectives.

Le stockage local est propre au navigateur et à l'appareil. Il peut être effacé avec les données de navigation : une sauvegarde JSON externe est donc indispensable. L'application ne synchronise pas les données entre appareils et ne les chiffre pas.

## Fiabilisation apportée

- Normalisation des données chargées ou importées pour éviter qu'une sauvegarde incomplète ou invalide ne bloque l'application.
- Confirmation avant remplacement des données lors d'un import.
- Alerte visible si l'enregistrement local échoue.
- Dates de formulaire calculées selon le fuseau local du navigateur.
- Protection des exports CSV contre l'exécution de formules à partir de texte utilisateur.
- Conservation des taux de change lors d'une réinitialisation, comme l'indique le message de confirmation.

## Déploiement GitHub Pages

La page d'accueil est `index.html`. Le fichier `.nojekyll` indique à GitHub Pages de publier les fichiers statiques sans transformer le README en page d'accueil.

Après chaque mise à jour de `main`, vérifier que l'URL GitHub Pages du dépôt affiche l'application et non la documentation.

## Limite d'hébergement

Le fichier fonctionne localement hors ligne. Si la page est hébergée sur un serveur, sa disponibilité hors ligne ou son installation comme application dépend également du cache du navigateur et d'un service worker, qui ne sont pas inclus dans ce dépôt.
