# Kakeibo Serenity

Carnet de budget japonais (Kakeibo) aux couleurs de Serenity Travel Life.
Saisie vocale, français / anglais, bilan PDF, envoi du bilan à la coach.

## Les deux versions

| Fichier | Où il fonctionne | Particularités |
|---|---|---|
| `index.html` | **Sur votre site** (n'importe quel hébergement) | Autonome, sans compte. Données enregistrées dans le navigateur de chaque cliente. Bilan PDF, résumé par WhatsApp / e-mail, sauvegarde en fichier. |
| `kakeibo-serenity-version-claude.html` | **Uniquement dans Claude** (page publiée sur claude.ai) | Partage du mois avec la coach, espace coach, notes de séance, PDF, taux d'épargne par mois visible par la coach seule. |

Le code de `index.html` est complet : le style, la page et le script sont dans un seul fichier.
Les images (logo, photo) sont intégrées dans le fichier.

## Installer `index.html` sur votre site

1. Mettez le fichier sur votre hébergement, par exemple dans un dossier `/kakeibo/`.
2. Ouvrez `index.html` et remplissez le bloc `CONFIG` (près du début du script) :
   - `whatsapp` : numéro au format international, sans `+` (ex. `262639552974`)
   - `email` : votre adresse e-mail
   - `bookingUrl` : votre lien de réservation
   - `siteUrl` : la page de vos accompagnements
   - `phoneIntl` : optionnel, rend le numéro cliquable
   Un champ vide masque le bouton correspondant.
3. Dans la page de votre site, ajoutez un bloc HTML :

```html
<iframe id="kakeibo" src="/kakeibo/index.html" title="Kakeibo Serenity" allow="microphone" style="width:100%;border:0;min-height:900px"></iframe>
<script>
addEventListener("message", function (e) {
  if (e.origin === location.origin && e.data && e.data.type === "kakeibo-height")
    document.getElementById("kakeibo").style.height = e.data.height + "px";
});
</script>
```

`allow="microphone"` est indispensable pour la dictée vocale.
La dictée utilise la reconnaissance vocale du navigateur (Chrome, Edge, Safari) ; elle est absente de Firefox.

## Limites de la version pour votre site

- Pas de tableau de bord des clientes : cela demande un serveur et une base de données.
  Le taux d'épargne par mois visible par la coach seule n'existe donc que dans la version Claude.
- Les données restent sur l'appareil de la cliente (bouton « Sauvegarder / Restaurer »).

## Dépendances

- Polices Google Fonts (Shippori Mincho, Zen Kaku Gothic New)
- jsPDF 2.5.1 chargé depuis cdnjs, pour le PDF

## Mettre en ligne sur Hostinger (site HTML)

1. Dans `index.html`, remplissez le bloc `CONFIG` (WhatsApp, e-mail, lien de réservation). `siteUrl` est déjà renseigné.
2. Connectez-vous à **hPanel** (hostinger.com), ouvrez **Sites web > Gérer** puis **Gestionnaire de fichiers**.
3. Ouvrez le dossier **`public_html`**, créez un dossier **`kakeibo`**, puis importez-y `index.html`.
4. Le carnet est alors accessible à l'adresse `https://www.serenitytravellife.com/kakeibo/` : vous pouvez déjà y renvoyer vos clientes par un simple lien.
5. Pour l'afficher dans une page existante, ouvrez le fichier HTML de cette page dans le Gestionnaire de fichiers, et collez le contenu de `integration-hostinger.html` à l'endroit voulu.
6. Testez sur téléphone, y compris le bouton « Dicter » (le site doit être en HTTPS, activé par défaut chez Hostinger).

## Logo

Le logo de l'application est le lotus de Serenity Travel Life, détouré sur fond transparent pour se poser sur les couleurs de la page (clair, sombre, bandeau du PDF).
- `assets/logo-lotus-transparent.png` : le lotus seul, fond transparent
- `assets/logo-serenity-travel-life-original.png` : le logo complet d'origine (fond noir)
Le logo est intégré dans `index.html` : pour le changer, remplacez les deux occurrences de l'image encodée (balise `<img>` de l'en-tête et constante `LOGO`).
