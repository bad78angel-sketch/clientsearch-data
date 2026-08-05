# Client Search PWA — DCUY

Application web de recherche clients DCUY, accessible depuis Chrome sans installation.

## Fichiers

- `index.html` — page principale de l'application
- `manifest.json` — configuration PWA
- `sw.js` — service worker (cache hors ligne)
- `clients.csv` — base de données clients (à placer ici)
- `icon.png` — icône de l'application (à placer ici)

## Déploiement sur GitHub Pages (gratuit)

1. Créer un dépôt GitHub nommé `clientsearch-pwa`
2. Uploader tous ces fichiers + `clients.csv` dans le dépôt
3. Aller dans Settings → Pages → Source : `main` → Save
4. L'URL sera : `https://votre-compte.github.io/clientsearch-pwa/`

## Mise à jour des données

Pour mettre à jour le fichier clients :
1. Aller sur GitHub → dépôt `clientsearch-pwa`
2. Cliquer sur `clients.csv` → icône crayon → Upload
3. Remplacer par le nouveau fichier → Commit
4. Les releveurs voient les nouvelles données dès le prochain chargement

## Partage avec les releveurs

Partager le lien GitHub Pages par :
- WhatsApp
- SMS
- QR Code (générer sur qr-code-generator.com)

## © 2026 bricengrang2026
