# VPN Turbo X — Site de présentation

Site statique (une page) présentant **VPN Turbo X**, avec téléchargement de l'APK en un clic.
Hébergé via **GitHub Pages**.

## Mettre à jour l'application téléchargée

Le bouton « Télécharger » du site pointe en **lien relatif** vers `vpn/vpn.apk`.

➡️ Pour changer l'app proposée au téléchargement, **remplace simplement le fichier `vpn/vpn.apk`**
par ta nouvelle version (même nom de fichier), puis commit + push.
Le site se met à jour automatiquement : les visiteurs téléchargeront toujours la dernière version.

```bash
cp /chemin/vers/ta-nouvelle-app.apk vpn/vpn.apk
git add vpn/vpn.apk
git commit -m "Mise à jour de l'APK"
git push
```

## Structure
- `index.html` — la page du site
- `vpn/vpn.apk` — le fichier APK servi au téléchargement (à remplacer par le vrai)
- `.nojekyll` — sert les fichiers tels quels (dont l'APK)
