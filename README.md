# Business — Gestion Financière

Application web autonome et installable pour suivre une activité financière hors ligne : portefeuille de projets, marché, module commercial, groupes, Business Plan complet, ressources et charges, comptabilité OHADA/SYSCOHADA, caisse, banques, stock, pilotage financier, projections sur cinq ans et rapports PDF, Excel et CSV.

## Utilisation

Ouvrir `index.html` dans un navigateur récent. Aucune installation ni connexion réseau n'est nécessaire pour utiliser la page locale.

Les montants sont saisis en BIF. La devise d'affichage globale peut être changée en BIF, USD ou CDF ; les taux de change sont modifiables dans la fenêtre dédiée.

La version courante est **1.0.0**. Elle est affichée dans la barre supérieure avec une icône bleu profond `#10243A` et figure dans le nom de l’application installée. Les icônes PWA SVG et PNG utilisent également cette couleur bleu profond.

## Charte graphique

- Bleu profond `#10243A` : navigation et identité institutionnelle.
- Vert émeraude `#0F8B75` : actions principales et croissance.
- Gris clair `#F4F7FA` : arrière-plan.
- Blanc `#FFFFFF` : cartes et formulaires.
- Or discret `#D99A36` : alertes et éléments premium.
- Texte principal `#172B3A` et texte secondaire `#64748B`.

Le bouton **Mode sombre / Mode clair** permet de changer de thème et mémorise le choix. Sans choix manuel, l'application suit la préférence système. Les animations discrètes sont désactivées lorsque le navigateur demande `prefers-reduced-motion`.

## Navigation et expérience utilisateur

- Navigation organisée en sections collapsibles : **Finances** (Trésorerie, Comptabilité, Stocks), **Opérations** (Commercial, Marché, Groupes et projets), **RH** et **Pilotage** (Business Plan, Portefeuille, Rapports), avec **Accueil** toujours accessible.
- Sidebar rétractable sur desktop et navigation mobile simplifiée (**Accueil**, **Finances**, **Commercial**, **Projets**, **Menu**), avec tiroir latéral complet, fermeture au clavier et adaptation des grilles, formulaires, tableaux et modales aux petits écrans.
- Recherche globale dans les sections et les données ; `Ctrl+K` ou `Cmd+K` place le curseur dans la barre de recherche pour ouvrir directement une section.
- Recherche globale dans les produits, groupes, membres, projets, lignes du business plan, collaborateurs, charges, équipements, opérations et articles de stock.
- Filtres par période, groupe actif, membre et projet, avec réinitialisation.
- Fil d’Ariane dynamique et actions rapides vers les formulaires fréquents.
- Cloche de notifications basée sur les soldes négatifs, les stocks négatifs et les contributions en attente.

La gestion des droits d’accès nécessite une authentification et des autorisations côté serveur ; elle n’est pas simulée dans cette application locale.

## Tableau de bord de pilotage

Le tableau de bord présente dix indicateurs : chiffre d’affaires, dépenses totales, résultat net, trésorerie disponible, capital investi, créances clients, dettes fournisseurs, valeur du stock, projets actifs et taux de rentabilité.

Les calculs utilisent les mouvements de caisse et les fiches de stock réellement saisis :

- le chiffre d’affaires correspond aux entrées catégorisées **Ventes** ;
- les dépenses totales correspondent aux sorties catégorisées ; le résultat net soustrait les charges d’exploitation au chiffre d’affaires, sans confondre les investissements ;
- la trésorerie comprend tous les mouvements, y compris les anciennes opérations encore non catégorisées ;
- le capital investi utilise les sorties **Équipement** lorsque celles-ci existent, sinon une estimation issue du Business Plan est clairement identifiée ;
- les créances et dettes sont suivies dans l’onglet **Données de pilotage**, avec leurs échéances et montants restant dus ;
- la valeur du stock est calculée article par article selon la méthode **CUMP** ou **FIFO** retenue dans le catalogue ou la règle globale.

Les graphiques couvrent l’évolution du chiffre d’affaires, les charges et le résultat net, la répartition des dépenses, le budget par rapport au réalisé, les flux de trésorerie, la rentabilité par activité et la performance par projet. Les projections sur cinq ans restent séparées et étiquetées comme des estimations non comptabilisées.

Les anciennes opérations sans catégorie restent visibles dans le journal avec le badge **À catégoriser**. Elles sont incluses dans la trésorerie, mais ne sont pas inventées comme ventes ou charges. Les clients, fournisseurs, créances, dettes et budgets peuvent être saisis dans **Comptabilité > Données de pilotage**.

## Module commercial

Le menu **Commercial** regroupe les sept espaces suivants :

- **Catalogue et prix** : catégories, produits et services, fournisseurs associés, prix d’achat et de vente, disponibilité et historique des prix. Une entrée d’historique est créée à la mise en catalogue et à chaque changement de prix.
- **Clients et fournisseurs** : répertoire partagé avec la comptabilité, avec coordonnées et modification des fiches.
- **Ventes et remises** : enregistrement des ventes, promotions globales ou par produit, remises en pourcentage ou en montant, paiement partiel et journal des ventes.
- **Commandes** : préparation des commandes, modification, conversion en vente et suivi de leur statut.
- **Livraisons** : liaison avec une commande ou une vente, adresse, statut et confirmation de livraison.
- **Factures et reçus** : génération automatique avec la vente, possibilité de générer ultérieurement une facture, aperçu imprimable et suivi du paiement.
- **Analyses** : chiffre d’affaires net, coût des ventes, marge brute, taux de marge, remises, analyse par produit et analyse mensuelle selon le filtre de période.

La marge brute est calculée ainsi : **total net après remise - quantité × coût d’achat unitaire**. Le taux de marge est la marge divisée par le total net. Les montants, coûts et marges sont conservés comme instantanés au moment de la vente afin de ne pas être modifiés rétroactivement par une évolution du catalogue.

Une vente à crédit reste comptée dans le chiffre d’affaires commercial, mais ne crée pas d’encaissement en caisse. L’option **Créer l’encaissement en caisse** enregistre uniquement le montant réellement payé. La suppression d’une vente demande confirmation et retire aussi sa facture et son encaissement lié.

Les ventes commerciales peuvent être exportées en CSV depuis le journal des ventes. Tous les documents et le catalogue sont inclus dans les sauvegardes JSON locales.

## Stocks et approvisionnements

Le nouvel onglet **Comptabilité et trésorerie > Stocks et approvisionnements** assure la traçabilité des quantités et des valeurs. L’ancienne fiche de stock est conservée pour compatibilité ; ses lignes sont reprises dynamiquement dans l’historique sans modifier la sauvegarde.

- **Catalogue et unités** : les articles utilisent le catalogue Commercial existant, avec unité, fournisseur, prix, stock minimum, suivi des quantités et méthode de valorisation propre à l’article.
- **Mouvements** : entrées, sorties, ajustements positifs ou négatifs, ventes et pertes/produits endommagés. Chaque mouvement conserve sa date, sa référence, son fournisseur, son projet et son coût appliqué. Une sortie excessive ou une saisie rétroactive créant un stock négatif ultérieur est refusée.
- **Inventaires physiques** : le formulaire compare la quantité théorique au compté. L’écart crée un ajustement tracé et daté, ou reste à zéro s’il n’y a pas de correction.
- **Alertes** : les seuils minimum et les stocks négatifs apparaissent dans le catalogue, les notifications et le tableau de bord.
- **Commandes et réceptions fournisseurs** : les bons d’achat sont distincts des commandes clients. Une réception vérifie `quantité reçue = acceptée + endommagée` et ne peut pas dépasser le reliquat commandé. Seules les quantités acceptées entrent en stock ; les dommages sont conservés comme trace sans gonfler le stock.
- **Valorisation** : **CUMP** recalcule le coût unitaire moyen après chaque entrée ; **FIFO** consomme les lots du plus ancien au plus récent. La règle globale est CUMP par défaut et chaque article peut choisir FIFO ou CUMP.
- **Rotation** : pour la période choisie, rotation = quantités sorties / stock moyen, et jours de rotation = jours de période / rotation. Les pertes et marchandises endommagées sont suivies séparément.
- **Ventes** : l’option **Dédduire du stock** crée une sortie liée à la vente. À l’annulation de la vente, un mouvement inverse est créé au lieu d’effacer l’historique.
- **Export** : le bouton **Exporter CSV** de l’historique produit les quantités, coûts, valeurs et soldes après mouvement.

La valorisation CUMP/FIFO est un indicateur de gestion opérationnel. Les états financiers OHADA restent calculés depuis le journal comptable : ne comptabilisez pas une seconde fois la même réception, vente ou sortie dans les deux modules.

## Portefeuille de projets

Le menu **Portefeuille** consolide les projets de tous les groupes. Chaque fiche projet contient maintenant une référence, une description, des objectifs, un responsable, un budget initial, un capital investi, des prévisions, un calendrier, un avancement physique, un niveau et une analyse de risques, un taux d’actualisation et un bilan de clôture.

Les indicateurs sont calculés à partir des données réelles liées au projet :

- les recettes combinent les ventes de caisse catégorisées **Ventes** et les ventes du module commercial rattachées au projet ;
- un encaissement lié à une vente commerciale n’est pas compté une seconde fois dans les recettes ; il reste utilisé comme flux de caisse réel pour la récupération du capital et la VAN ;
- les dépenses réalisées sont les sorties de caisse catégorisées rattachées au projet ; les anciennes opérations non catégorisées ne sont pas inventées comme dépenses ;
- le capital investi correspond aux sorties **Équipement** de caisse. Si aucune sortie de ce type n’existe, le capital saisi dans la fiche est utilisé et identifié comme estimation ;
- le budget consommé additionne les dépenses réalisées et, uniquement lorsque le capital vient de la fiche, le capital non encore passé en caisse, afin d’éviter tout double comptage.

Les formules affichées sont :

- **Écart budgétaire** = budget initial - budget consommé ;
- **taux d’exécution budgétaire** = budget consommé / budget initial ;
- **résultat et marge nette** = recettes - budget consommé, avec marge nette en pourcentage des recettes ;
- **ROI** = résultat net / capital investi ;
- **délai de récupération** = nombre de jours entre le début et le moment où les flux de caisse cumulés récupèrent le capital investi ;
- **VAN** = somme actualisée des flux de caisse, avec le capital investi comme flux initial, lorsque des flux et un taux d’actualisation sont disponibles.

La rentabilité prévisionnelle utilise les recettes et dépenses prévisionnelles de la fiche, avec un ROI prévisionnel basé sur le capital investi ; si les dépenses prévisionnelles sont à zéro, le budget initial sert de référence. Les prévisions restent clairement distinguées du réalisé. Le calendrier calcule aussi un avancement calendaire, tandis que l’avancement physique reste saisissable manuellement.

Les ventes et commandes du module commercial peuvent être rattachées à un projet. Leur rattachement est repris dans les encaissements de caisse et dans les analyses du portefeuille.

## Business Plan et planification financière

Le module **Business Plan et budgets** comprend maintenant quatre espaces supplémentaires :

- **Hypothèses** : volumes et prix de vente, croissance des volumes et des prix, production, coûts variables unitaires, charges fixes, autres investissements, durée d’amortissement, impôt, taux d’actualisation, délais clients/stock/fournisseurs et situation d’ouverture.
- **Financement et BFR** : apports en capital, emprunts avec taux, durée et différé, subventions, besoin de financement et détail du besoin en fonds de roulement.
- **Prévisions 5 ans** : trésorerie annuelle, compte de résultat prévisionnel, bilan prévisionnel avec contrôle d’équilibre et plan de trésorerie détaillé.
- **Scénarios et sensibilité** : scénarios pessimiste, central et optimiste modifiables, comparaison des résultats et VAN, matrice de sensibilité des volumes/coûts et seuil de rentabilité.

Le modèle utilise un amortissement linéaire des équipements et des autres immobilisations. Les produits initiaux restent des stocks et sont inclus dans le BFR, sans être amortis. Les flux de financement sont enregistrés au démarrage ; les emprunts ont un échéancier de capital et d’intérêts. L’impôt est calculé seulement sur un résultat imposable positif. Le bilan est reconstruit année par année et son contrôle d’équilibre doit rester proche de zéro.

Le bouton **Synchroniser les projections manuelles** transpose le scénario sélectionné dans les projections existantes de la caisse : production annuelle, ventes mensuelles et charges mensuelles (coûts variables, charges fixes, amortissements, intérêts et impôt). Les projections manuelles restent modifiables après synchronisation.

L’export CSV du Business Plan et l’impression sont disponibles dans l’espace **Prévisions 5 ans**.

## Ressources et charges

Le menu **Ressources et charges** centralise les collaborateurs, les départements, les rémunérations, les charges opérationnelles et les équipements :

- **Employés et départements** : fonctions, responsabilités, contrat, rémunération de base, coordonnées, statut et centre de coût par défaut. Les projets existants sont également disponibles comme centres de coûts.
- **Rémunérations et primes** : salaires, primes et commissions avec collaborateur, référence ou bulletin, période, montant et statut de paiement.
- **Charges et déplacements** : charges administratives, fonctionnement, déplacements, équipements et autres dépenses, avec fournisseur, collaborateur, pièce et centre de coût.
- **Équipements** : registre opérationnel avec numéro de série, acquisition, affectation, coût, centre de coût et statut.
- **Rapports par centre de coût** : salaires, primes, commissions et charges ventilés par période `AAAA-MM` et par département ou projet, avec distinction entre payé et en attente.

La date de la pièce doit appartenir à la période d’imputation. La date de paiement est distincte. Chaque paiement réel crée un mouvement de trésorerie et une écriture OHADA liée, dans le compte de caisse ou bancaire choisi : compte **62** pour les rémunérations, **61** pour les charges et déplacements, et **21** pour les équipements. Les lignes payées et leurs mouvements de trésorerie sont verrouillés pour éviter une désynchronisation ; une période clôturée bloque les nouvelles imputations et paiements.

Le registre des équipements ne comptabilise pas automatiquement son coût. Pour une acquisition réelle, enregistrez aussi une charge de nature **Équipement** et liez-la à l’équipement afin de conserver la traçabilité sans double comptage. Les suppressions de collaborateurs, départements, projets ou groupes sont bloquées lorsqu’ils sont encore utilisés par des charges ou des affectations.

## Comptabilité OHADA/SYSCOHADA — RD Congo

Le module **Comptabilité et trésorerie > Comptabilité OHADA** utilise une base de comptes inspirée du SYSCOHADA pour la RD Congo. Le plan est configurable : les comptes peuvent être ajoutés, renommés ou désactivés, mais la nature d’un compte déjà utilisé dans le journal ne peut pas être changée. Cette base est un outil de gestion et non une certification de conformité ; les règles définitives doivent être validées par un expert-comptable selon l’activité et l’exercice.

### Règles comptables appliquées

- toute écriture manuelle comporte au moins deux lignes et doit avoir **total débit = total crédit** ;
- chaque ligne utilise un compte actif et un seul montant, au débit ou au crédit ;
- le grand livre, la balance générale, le compte de résultat et le bilan sont calculés depuis les écritures, et non depuis une simple liste de recettes et de dépenses ;
- les soldes d’ouverture des comptes de caisse et de banque sont comptabilisés contre le report à nouveau ou le capital, selon le cas ;
- les factures clients et fournisseurs peuvent créer leurs écritures : débit clients/créditeur produits pour une créance, et débit charges/créditeur fournisseurs pour une dette ;
- les règlements partiels créent un mouvement de trésorerie et soldent la créance ou la dette correspondante ; les relances sont seulement tracées localement et n’envoient aucun message externe ;
- les immobilisations ont une acquisition comptabilisée, une durée d’utilisation, une valeur résiduelle et un amortissement linéaire mensuel. Le mois d’acquisition est inclus et l’amortissement est plafonné à la durée de vie ; la valeur nette est le coût moins les amortissements cumulés ;
- la clôture d’une période comptabilise les amortissements puis transfère les produits et charges au compte **13 · Résultat de l’exercice**. La période est ensuite bloquée pour les nouvelles écritures ; il est recommandé de clôturer les périodes dans l’ordre chronologique.

Les boutons **Comptabiliser la trésorerie**, **Comptabiliser les factures** et **Comptabiliser les acquisitions** traitent les anciennes données ou les saisies effectuées sans écriture liée. Les écritures automatiques sont identifiables dans le journal et ne doivent pas être saisies une seconde fois manuellement.

### Trésorerie et banques

- la caisse physique et chaque compte bancaire sont reliés à un compte du grand livre ;
- les entrées et sorties peuvent créer leur écriture avec une contrepartie choisie ou déduite de la catégorie ;
- un transfert entre deux comptes crée deux volets et une écriture débit/crédit entre les comptes de trésorerie ; il est exclu du consolidé pour éviter de gonfler les liquidités ;
- le rapprochement bancaire compare le solde du relevé au solde comptable à la date du relevé. Un écart nul permet de marquer les mouvements comme rapprochés ; un écart reste signalé pour analyse ;
- le tableau des flux de trésorerie distingue exploitation, investissement, financement et mouvements non classés. Les projections du Business Plan restent des estimations séparées.

### Créances, dettes et états financiers

Les factures à recevoir et à payer ont un numéro, une date, une échéance, un montant et des règlements partiels. La balance âgée classe les soldes non échus, les retards de 1–30, 31–60, 61–90 et plus de 90 jours. Les états financiers présentent le compte de résultat, le bilan avec contrôle de l’équation patrimoniale, les flux de trésorerie et la situation par projet ainsi que le consolidé.

## Rapports et documents

Le menu **Rapports et documents** produit des documents professionnels pour les dirigeants, associés, partenaires et investisseurs. L’identité de l’entité (raison sociale, identifiant/RCCM, adresse, téléphone et e-mail) est enregistrée dans la sauvegarde JSON et reprise sur chaque document.

Le catalogue comprend :

- **Rapports financiers** : compte de résultat, bilan, flux de trésorerie et contrôle de l’équation patrimoniale ;
- **États de caisse** : mouvements, entrées, sorties, soldes des comptes et flux nets ;
- **Rapports de ventes** : ventes commerciales et de caisse, remises, reste à encaisser, marges et analyse par produit ;
- **États de stocks** : soldes valorisés CUMP/FIFO, alertes et mouvements de la période ;
- **Rapports de projets** : budgets, avancement, risques, recettes, résultat et clôture ;
- **Business Plans** : scénarios, investissements, compte de résultat, bilan et trésorerie sur cinq ans ;
- **Bilans des groupes** : membres, contributions déclarées, projets et situation financière liée ;
- **Rapports de rentabilité** : projets, produits et charges par centre de coût ;
- **Créances et dettes** : balance âgée clients/fournisseurs, échéances, règlements partiels et retards ;
- **Rapports de clôture** : périodes clôturées, résultats, écritures et amortissements.

Les filtres de début/fin, de groupe, de devise et de scénario Business Plan sont appliqués à l’aperçu. Les documents sont générés localement, sans service externe et sans dépendance réseau :

- **PDF** : mise en page institutionnelle, pages A4 portrait ou paysage, tableaux paginés et numérotation ;
- **Excel `.xlsx`** : feuille de synthèse, onglet par section, styles, largeurs de colonnes et valeurs numériques ;
- **CSV** : en-tête d’entité, période, devise, date d’édition, synthèse et sections, avec BOM UTF-8 pour Excel.

Les montants sont convertis selon les taux enregistrés dans l’application. Les projections du Business Plan restent identifiées comme estimations et ne sont pas ajoutées aux états comptables. Les ventes de caisse liées à une vente commerciale ne sont pas comptées deux fois ; les charges par centre de coût sont une analyse de gestion et non un second passage au résultat.

## Données et sauvegardes

- Les données sont enregistrées dans le `localStorage` du navigateur utilisé.
- Exporter régulièrement une sauvegarde JSON avec **Exporter JSON** et la conserver en lieu sûr.
- **Importer JSON** demande une confirmation avant de remplacer les données actuelles.
- La réinitialisation efface les données métier, mais conserve les taux de change actuels.
- Les exports CSV du marché, des ventes commerciales, du journal de caisse, du journal comptable, des états financiers et de la clôture sont disponibles dans leurs sections respectives.
- Le centre **Rapports et documents** fournit en plus des exports PDF, Excel `.xlsx` et CSV pour les dix rapports du catalogue.
- Lors de l'ouverture d'une sauvegarde créée avant le module OHADA, les anciennes opérations de caisse sont rattachées à la **Caisse principale**. Elles ne sont pas transformées rétroactivement en écritures : utilisez les boutons de comptabilisation après avoir vérifié leur contrepartie.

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

## Installation sur téléphone

L'application est une PWA avec un manifeste, des icônes SVG et maskable, des PNG 192/512 px et un service worker. Les fichiers sont dans `manifest.webmanifest`, `sw.js` et `icons/`.

- Android / Chrome ou Edge : ouvrir l'URL HTTPS du site, puis menu ⋮ > Installer l'application ou Ajouter à l'écran d'accueil.
- iPhone / Safari : ouvrir l'URL HTTPS du site, puis Partager > Sur l'écran d'accueil.
- Le bouton **Installer** lance le prompt lorsque le navigateur le propose ; sinon, il ouvre une fenêtre avec ces instructions.

Après la première visite en ligne, l'application peut être ouverte hors ligne. Le service worker nécessite HTTPS ou localhost ; il ne s'active pas en ouvrant `index.html` via `file://`.

## Limite d'hébergement

Le mode hors ligne et l'installation nécessitent une première visite via HTTPS (ou localhost). Les données restent locales et ne sont pas synchronisées entre appareils.
