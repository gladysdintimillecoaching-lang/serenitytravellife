# Kakeibo Serenity avec comptes séparés : prompt Hercules

Ce prompt décrit l'application complète : un compte par cliente, un espace coach, le partage du mois avec consentement.
Mode d'emploi : créez un projet Hercules nommé **Kakeibo Serenity**, collez le message ci-dessous, vérifiez l'aperçu avec la checklist, puis publiez.
Rien de personnel n'est inclus : le téléphone, l'e-mail, le lien de réservation, le logo et la photo se renseignent ensuite dans les Réglages de l'application.

## Message 1

```
Crée une application web responsive, mobile en priorité, appelée « Kakeibo Serenity », pour une coach en développement personnel (hypnothérapie, PNL) : Gladys Dintimille, Serenity Travel Life. L'application est un carnet de budget japonais (Kakeibo, 家計簿) en pleine conscience. Chaque cliente a son propre compte privé. Toute l'interface est en français, avec un bouton pour passer en anglais. Application installable sur l'écran d'accueil (PWA).

DESIGN (style spa japonais, sobre et apaisant)
- Couleurs : fond céladon #E7ECE8, cartes « washi » #F5F7F3, texte indigo foncé #1F2A3C, gris doux #5C6972, lignes #C9D3CC, accent indigo #2F4A6B, matcha #56744A, prune #994C68, kaki #B85A24, bois de hinoki #B8935C.
- Polices : Shippori Mincho pour les titres, Zen Kaku Gothic New pour le texte. Titre principal « Kakeibo » avec « 家計簿 » en doré à côté.
- Fine frise de vagues en dessous de l'en-tête, cartes aux coins arrondis, boutons arrondis, beaucoup d'espace. Thème clair uniquement.
- Une zone de marque en haut avec le logo (téléversé par la coach) et « Serenity Travel Life, Coaching · Bien-être ».

COMPTES ET RÔLES
1. Cliente : crée son compte avec email + mot de passe (8 caractères minimum), prénom. Case obligatoire « J'accepte que mes données soient enregistrées dans mon compte privé ». Lien « Mot de passe oublié ? » (email avec lien valable 1 heure). Email de bienvenue.
2. Coach : un seul compte coach, créé à l'installation avec l'email du propriétaire du projet.
- L'inscription des clientes est protégée par un « code d'accès » que la coach définit dans les Réglages et communique à ses clientes. Sans le bon code, pas d'inscription.
- Chaque cliente ne voit JAMAIS les données d'une autre cliente. La coach ne voit que les mois que la cliente a choisi de partager (voir PARTAGE).
- Une cliente peut exporter ses données (fichier JSON) et supprimer définitivement son compte et toutes ses données depuis « Mon compte ».

LE CARNET DE LA CLIENTE (un mois à la fois, navigation mois précédent / suivant)
- Question 1 « Combien ai-je ? » : revenus du mois, charges fixes (loyer, factures…). Le disponible après charges se calcule seul.
- Question 2 « Combien je veux épargner ? » : objectif d'épargne du mois.
- Question 3 « Combien je dépense ? » : journal des dépenses avec montant, description, date et une catégorie parmi Besoins, Envies, Culture, Imprévus. Un cercle de pinceau japonais (ensō) montre la part du budget dépensée et le reste à dépenser (passe au kaki en cas de dépassement). Barres de répartition par catégorie avec les couleurs indigo, prune, matcha, kaki. Suppression d'une dépense avec possibilité d'annuler.
- Question 4 « Comment m'améliorer ? » : deux zones de texte « Ce qui s'est bien passé ce mois-ci » et « Ce que je change le mois prochain ».
- Encadré « Avant d'acheter, je respire » avec 5 questions : Puis-je vivre sans cet objet ? Mon budget me le permet-il vraiment ? Vais-je réellement l'utiliser ? Ai-je la place pour lui ? Comment est-ce que je me sens aujourd'hui : calme, stressée, fatiguée ?
- Choix de la devise : €, $, £, CHF, Ar, ฿, FCFA. Les revenus, charges fixes et objectif d'un nouveau mois reprennent ceux du mois précédent.
- Au premier lancement, afficher un mois d'exemple clairement marqué « Exemple » avec un bouton « Commencer mon carnet ».

SAISIE VOCALE
- Bouton « Dicter » à côté du formulaire de dépense, utilisant la reconnaissance vocale du navigateur. Exemple : « 12 euros 50, déjeuner au restaurant » remplit le montant (12,50), la description et propose la catégorie d'après les mots (courses, loyer, essence → Besoins ; restaurant, café, vêtements → Envies ; livre, cinéma, cours → Culture ; réparation, urgence, panne → Imprévus). La cliente vérifie puis ajoute.
- Boutons « Dicter » aussi sur les deux zones de la question 4.
- Si le navigateur ne le permet pas, masquer les boutons sans message d'erreur.

PARTAGE AVEC LA COACH (consentement)
- Dans le carnet, un bloc « Partager avec ma coach » explique : « Pour le mois affiché, votre coach verra : revenus, charges fixes, épargne visée, dépenses par catégorie et votre bilan écrit. Jamais le détail de chaque dépense. Vous pouvez retirer le partage quand vous voulez. »
- Boutons : « Partager ce mois avec ma coach » (devient « Mettre à jour le partage » si déjà partagé, avec la date du partage), « Retirer ce mois », « Tout retirer ». Seule la cliente peut partager ou retirer ; la coach ne peut pas modifier ni supprimer un partage.
- Le partage est une copie figée du mois au moment du clic (revenus, charges fixes, objectif, total dépensé, total par catégorie, bilan écrit). Le détail des dépenses n'est jamais transmis.
- Quand la coach écrit une note de séance pour un mois, la cliente la voit dans le bloc « Notes de ma coach ».

ESPACE COACH (visible uniquement par la coach)
- Liste « Mes clientes » : seules celles qui ont partagé au moins un mois, triées par dernier partage, avec nombre de mois partagés.
- Fiche d'une cliente, avec un sélecteur de mois partagés : revenus, charges fixes, disponible après charges, objectif d'épargne, budget du mois, dépensé, reste à dépenser ou dépassement du budget, épargne possible, pastille « Objectif atteint » (vert) ou « Objectif non atteint » (kaki), répartition des dépenses par catégorie, bilan écrit de la cliente.
- Épargne réalisée = revenus moins charges fixes moins dépensé. Taux d'épargne = épargne réalisée divisée par les revenus, en pourcentage. Afficher le taux d'épargne du mois, un tableau « Épargne réalisée par mois » (mois, montant, taux), et la progression depuis le premier mois partagé, par exemple « 14,6 % → 47,5 %, soit +32,9 points ». Ces informations sont visibles uniquement par la coach, jamais par la cliente.
- Zone « Mes observations pour la séance (visibles par la cliente) » enregistrée par mois.
- Bouton « Générer le bilan en PDF » : PDF A4 avec bandeau indigo et logo, titre « Bilan Kakeibo », mois et prénom, les quatre questions avec chiffres, barres par catégorie, épargne possible, bilan écrit, section « Observations de la coach » (note ou lignes vides), pied de page avec le nom, le téléphone et le site de la coach. La cliente peut aussi télécharger son propre bilan en PDF.

BLOC COACH EN BAS DE PAGE
- Encadré indigo avec photo ronde (bordure dorée), « Gladys Dintimille, Présidente, thérapeute », « Hypnothérapie ericksonienne, PNL, guide spirituelle », titre « Votre rapport à l'argent raconte une histoire », texte « Derrière chaque dépense il y a une émotion. En séance individuelle, avec l'hypnothérapie et la PNL, nous travaillons l'estime de soi, la confiance et les habitudes qui se cachent derrière les chiffres. », « Coaching personnel · 110 € / heure », boutons « Réserver une séance » et « Découvrir mes accompagnements ».

RÉGLAGES (coach)
- Téléversement du logo et de la photo, téléphone, email, lien de réservation, lien du site, numéro WhatsApp, code d'accès des clientes, nom de l'expéditeur des emails. Un bouton masqué si son champ est vide.
- Liste des clientes avec possibilité de désactiver un compte.

RÈGLES IMPORTANTES
- Données financières personnelles : tout est privé par défaut, chiffré en transit, aucune donnée visible sans connexion. Montants arrondis à 2 décimales, jamais négatifs en saisie.
- Rien n'est envoyé à la coach sans clic explicite de la cliente.
- Mentions : lien « Confidentialité » expliquant quelles données sont enregistrées, et le droit de les exporter ou de les supprimer.

CHECKLIST DE VÉRIFICATION
1. Deux comptes clientes différents ne voient jamais les données l'un de l'autre.
2. Sans code d'accès valide, l'inscription est refusée.
3. La coach ne voit une cliente qu'après un partage, et ne voit jamais le détail des dépenses.
4. Le taux d'épargne n'apparaît nulle part côté cliente.
5. « Tout retirer » fait disparaître la cliente de la liste de la coach.
6. La dictée « 12 euros 50, déjeuner au restaurant » donne 12,50, « Déjeuner au restaurant », catégorie Envies.
7. Le PDF tient sur une page A4 et les accents sont corrects.
8. Suppression du compte : les données disparaissent aussi chez la coach.
```
